# Cycle

A quiet, private period tracker that lives on your phone.
No account, no server, no analytics: everything you log stays on your device.

## What it does

- **Log periods** with one tap, and mark when they end.
- **Predicts the next period** as a likely date *and* a range (for example "13–15 Dec"), which narrows as you log more cycles.
- **Handles unusual cycles.** Cycles that look like a missed log or a one-off outlier are left out of the average automatically, and you can include or exclude any cycle by hand.
- **Late reminder.** From the day after the expected date you get a notification every morning until you log your period; logging it stops the reminder.
- **Small calendar** with period, predicted and fertile days.
- **PIN lock.** Your data is encrypted on the device with a key derived from your PIN (PBKDF2 + AES-GCM).
- **Import** from Flo, Clue, Apple Health (`export.xml`), CSV, or just a list of pasted dates.
- **Backups** as a file you keep wherever you like (optionally encrypted with your PIN).
- **Optional extras**, off by default: daily notes (flow, pain, mood) and a pill reminder.

## Privacy

- Your data is stored only in the app's storage on your phone.
- The page forbids every network connection (`Content-Security-Policy: connect-src 'none'`), so it cannot send data anywhere, even by mistake.
- No cookies, no trackers, no third-party code. The only files on this site are the app itself and its icons.
- The flip side: if you delete the app from your Home Screen, its data goes with it. Make a backup now and then.

## Install on iPhone

1. Open this site's address in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Always open Cycle from the Home Screen icon: that is where your data lives (not in the Safari tab).

It also works offline after the first visit.

## Set up the late reminder (once)

A web app cannot schedule notifications by itself, so Cycle uses the **Shortcuts** app on your phone. Nothing leaves the device.

**1. Shortcut named exactly `Cycle Date`**
- One action: **Save File** (*Salva file*) with *Shortcut Input*
- Folder: **Shortcuts**, file name: `cycle-date.txt`
- *Ask Where to Save*: off, *Overwrite If File Exists*: on

**2. Personal automation**: **Time of Day** (*Ora del giorno*), daily, at the time you want, **Run Immediately**
1. **Get File** `cycle-date.txt` from the Shortcuts folder (*Error If Not Found*: off)
2. **Get Dates from Input** (*Ottieni date dall'input*)
3. **If** *Current Date* **is after** *Dates*
4. → **Show Notification** "Cycle check"

Then open the star menu → **Reminders** in Cycle and tick **The two shortcuts are set up**.
Whenever the expected date changes, Cycle opens Shortcuts for a second to save it; swipe back to Cycle.

## How predictions work

- Cycle lengths under 15 or over 90 days are ignored.
- A cycle about twice the usual length is treated as a probably missed log.
- Cycles far from your median (more than 7 days, or 3 robust standard deviations) are treated as outliers.
- The next date is a weighted average of your last six counted cycles (28 days until you have data). The range comes from how much your cycles vary, between ±1 and ±7 days.
- Fertile days are an estimate (ovulation about 12 days before the next period) and are hidden when you are late.

Sources: Bull et al. 2019, *npj Digital Medicine*; Li et al. 2021, *JAMIA*; FIGO normal limits (StatPearls).

**Cycle is not a medical device and not a method of contraception.**

## Credits

The handwriting and the paper background are original drawings by the author and are not licensed for reuse.
The text font is Carlito (SIL Open Font License).
