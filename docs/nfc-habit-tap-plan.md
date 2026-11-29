# NFC sticker habit logging: parked plan

**Status: paused (Nov 2026).** Nothing here is built. NFC stickers were dropped because tapping the phone on a sticker adds friction; dedicated hardware is being considered instead. Most of the backend design below (the `habit-tap` endpoint) applies to hardware too, so start there either way.

---

## Goal

Tick a habit by tapping the iPhone on an NFC sticker placed where the habit happens, with no app to open.

## Decisions made

- **iPhone Shortcuts**, not a Wallet pass or a native app.
- **One sticker per habit.** Each sticker gets its own Shortcuts personal automation ("When NFC tag is scanned", Run Immediately, Notify When Run off). It passes a short habit id to one shared **Log Habit** shortcut.
  - This is the only workable setup: Shortcuts can't read a tag's contents, only recognise which physical tag was tapped. Writing a `shortcuts://` URL onto the tag instead makes iOS show a banner you have to tap, so it doesn't run immediately.
  - Send a **short id** (`skincare`), not the stored habit key (`'Minoxidil (AM)'`). The server maps ids to keys, so a mapping can be fixed without re-recording an automation.
- **Paired habits use one sticker.** The first tap ticks session 1 and the next tap ticks session 2. It always ticks the first session not yet done; if both are done it replies "both done today".
- **Feedback:**
  - Success: one vibration, plus a notification showing `message` (e.g. "Skincare ✓ — 6 days running").
  - Failure: two vibrations (Vibrate, Wait 1 s, Vibrate), plus "Didn't log: `message`".
- **Reply contract:** `{ "ok": boolean, "message": string }`. A repeat tap on the same day returns `ok: true` with "already logged today" and writes nothing.

## Sticker map

| Id | Where | Ticks (`DAILY_HABITS` key) |
|---|---|---|
| `bed` | Bedroom | `Make bed + open window` |
| `supplements` | Kitchen | `Supplements` |
| `posture` | Office | `Posture 1`, then `Posture 2` |
| `skincare` | Bathroom | `Skincare` |
| `minoxidil` | On the bottle | `Minoxidil (AM)`, then `Minoxidil (PM)` |

---

## Build plan

### 1. New Edge Function `supabase/functions/habit-tap`

This is a new function rather than a change to `habit-check`, so Bonjour-hi's reply format stays untouched.

- **Request:** `POST { "habit": "<id>" }` with the `x-habit-secret` header.
- **Today's date:** the server works out today's `dayKey` itself, from America/Toronto time with the 3 am reset (matching `RESET_HOUR` in `js/app.js`). The caller doesn't send a date.
- **Id lookup:** a `TAPS` table at the top of the file maps each id to a list of keys, e.g. `posture: ['Posture 1', 'Posture 2']`. It ticks the first key not yet done.
- **Writing:** the same read-the-day, change-one-key, write-it-back logic as `habit-check`. It only ticks (never unticks) and never touches the week row or social plans.
- **Streak:** the number of consecutive days, ending today, on which that key is done, counted from recent `daily_state` rows.
- **Reply:** always HTTP 200, so the client can always read the body:
  - `{ ok: true, message: "Skincare ✓ — 6 days running" }` ("first day" when the streak is 1)
  - `{ ok: true, message: "Skincare — already logged today" }`, or "Posture — both done today"
  - `{ ok: false, message: "Unknown habit 'skincre'" }`, "Not authorised", "Database error"

### 2. Log Habit shortcut

1. Receive text input (the habit id).
2. Get Contents of URL: POST to `https://qbyuyoiiuoaeinvfiudv.supabase.co/functions/v1/habit-tap`, with headers `x-habit-secret` and `Content-Type: application/json`, and a JSON body `{ habit: <input> }`.
3. Read `ok` and `message` from the dictionary.
4. If `ok`: Vibrate, then Show Notification with `message`. Otherwise: Vibrate, Wait 1 s, Vibrate, then Show Notification "Didn't log: `message`".

### 3. App change (`js/app.js`)

The app re-reads today only when it returns to the foreground (`refreshState()`). If Safari is open on the tracker during a tap, it may never go to the background. The next in-app tick would then send an old copy through `state-write`, which replaces the whole day and **wipes the external tick**.

Fix: also call `refreshState()` every 60 s while the page is visible, and on the window `focus` event. This leaves a small remaining window: an external tick followed by an in-app tick within the same minute. Making `state-write` merge the day instead of replacing it would close it, but that's a bigger change.

This applies to **any** external writer that runs while the app is open, hardware included.

### 4. Docs
- Add `habit-tap` to the Edge Functions table in `CLAUDE.md`.
- Bump `?v=N` on `app.js`.
- Write the setup steps in `nfc/README.md`.

---

## Known limits

- **Offline taps:** if the request fails at the network level, Shortcuts stops with its own error banner. It has no try/catch, so the two-vibration failure path only runs for errors the server reports.
- **Locked phone:** NFC automations need the phone awake and probably unlocked. This was never tested.
- **The secret lives in the shortcut.** Never share or publish the shortcut.
- **Routine habits:** ticking Posture by sticker skips its steps list in the app.

## Sticker buying notes

- Use NTAG215 or NTAG216 chips; both work with iPhone automations.
- **Metal kills reads.** Use anti-metal stickers on a fridge or an aluminium minoxidil foam can.
- **Bathroom:** use waterproof PET or epoxy stickers.
- **Small curved surfaces** like a bottle need small round stickers (about 25 mm).
- **The automation is tied to the physical sticker.** For a new minoxidil bottle, move the sticker across, or re-record the automation for a new one.
- The iPhone's reader is at the top back of the phone.

---

## If you go the hardware route instead

`habit-button/` already has ESP8266 sketches (`in_bed_by_11`, `minoxidil_am`, `minoxidil_pm`, `morning_mobility`, `evening_mobility`, `statin_magnesium_coq10`). Each one calls `state-read`, flips one key, then sends the **whole** state back through `state-write`.

That works, but on an ESP8266 the gap between the read and the write is seconds, not milliseconds. Anything written in that gap (from the app, Bonjour-hi or another button) is overwritten.

New hardware should call a single-habit endpoint instead: `habit-check` as it is, or `habit-tap` above, which also handles today's date, paired sessions and a reply that can drive an LED or buzzer. Some existing sketches also target habits that are no longer in `DAILY_HABITS` (e.g. evening mobility); check the keys before reusing them.
