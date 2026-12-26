# 08 — Product Flows (how a user interacts with Ritmova)
> **Status:** draft · **Depends on:** 00, 02 · **Last change:** 2026-12-26 (review O4, O10, O13)
> **Open questions:** see the bottom of this file

Brand words (Pulse, Rhythm, Remix, Rest day, Set, Check-in) appear here because this file describes the UI.

## 1. Full journey
```
 1. DISCOVER                2. ONBOARD (bot, < 60 s)                           3. READY
 ─────────────              ─────────────────────────────────────────────     ──────────
 friend share / story  ──►  /start ─► language (EN/FA/RU)                     first Check-in
 creator deep link          ─► timezone (send location or pick city)          scheduled
 (t.me/bot?start=pack_x)    ─► pick a Set (starter or the deep-linked one)
                            ─► confirm reminder times (morning/night/digest)

 4. DAILY LOOP (everything in the user's local time)
 ┌───────────────────────────────────────────────────────────────────────────────────────┐
 │ 08:00  Morning digest   📷 Rhythm image + streak + one-line caption                   │
 │ slot   Check-in message "Morning Check-in · 1/3 — Slept 7h+?"                          │
 │          [Yes] [No]                                                                    │
 │          [Skip] [Skip rest] [↩ Edit last]                                              │
 │          tap ─► same message edits to 2/3 ─► 3/3 ─► "Done ✓ 3/3"  [Open Ritmova]       │
 │ expired = missed; a larger window gives more time                                      │
 │ day end + 72 h    ─► day locked into daily_snapshots ─► streak updated                 │
 └───────────────────────────────────────────────────────────────────────────────────────┘

 5. MINI APP (Phase 2)                         6. GROW / SHARE                 7. PRO (Phase 3)
 Queue  · soonest to expire                   Remix a community Pulse        Stars subscription
 Rhythm · profile graph, quarter / year       Create your own Pulse          features you choose  
 Pulse Map per Pulse (private)                Share a pixel image            later (all free now)
 Library· Sets ranked by 30-day retention       (no titles or answers)
 Settings· calendar, week start, slots        Public profile /u/handle
```

## 2. Onboarding (Phase 1, bot)
```
/start ──► "Welcome to Ritmova" + [English] [فارسی] [Русский]
       ──► "Where are you?" [📍 Send location] [Pick city]
       ──► "Pick a Set to start" [🌱 Wellbeing (3)] [⚡ Productivity (4)] [🧘 Mindful (3)]
              (deep link pack_x → this step is skipped)
       ──► "When should I check in?  Morning 09:00 · Night 21:00 · Digest 08:00"  [✓ All good] [Change]
              (shows only the slots the Set uses; one tap confirms all)
       ──► "You're set. First Check-in: today 21:00"  (or start now if the time already passed)
```
Target: 5 taps on the happy path (language 1, location 2, Set 1, times 1), 6 or fewer worst case, and under 60 s.

## 3. Check-in (Phase 1, bot)
```
Morning Check-in · 1/3          Morning Check-in · 2/3          Morning Check-in · 3/3          Done ✓ 3/3
Slept 7h+?                ──►   Energy level?             ──►   Main focus today?        ──►   Streak: 6 days
[Yes] [No]                      [1][2][3][4][5]                 [Work][Study][Family]          [Open Ritmova]
[Skip][Skip rest][↩]            [Skip][Skip rest][↩]            [Health][Other]
                                                                [Skip][Skip rest][↩]
```
- **Skip** records a skipped answer. Its meaning follows that Pulse's skip setting (counts as done, excluded, or counts as miss).
- **Skip rest** skips all remaining Pulses in this Check-in.
- **↩ Edit last** goes back one step.

## 4. Missed day & forgiveness
```
Day D passes without answers
  ├─ Pulse still inside its answer window: stays in the queue as "Yesterday"                    → answer or skip
  ├─ window over: missed, final
  ├─ use a Rest day: "/settings → Rest day for yesterday" (allowance per month)                 → tile gets the Rest marker
  └─ D end + 72 h: day-close finalizes it → the tile is fixed forever
```

## 5. Creating & changing a Pulse (Phase 2, TApp)
```
Create ─► type (Yes/No · Scale · Categories) ─► question + options (+ weights) ─► translations (optional)
       ─► state: DRAFT (editable)
first answer by anyone ─► state: LOCKED (read-only, only stop / archive / delist / add translation)
want a change? ─► [Remix] ─► new DRAFT copy (lineage kept) ─► optionally mark the old one "replaced by …"
```

### Leaving a Pulse
```
Stop    ─► gone from today's queue, no new entries; stays in my list                    ─► [Restart] continues the same history
Archive ─► stop + hidden from my list; still counts in my Rhythm      ─► [Unarchive]
Delist  ─► owner of a public Pulse: out of the library, no new users  ─► [Relist]
```
None of these affects other users. There is no delete and no pause.

A Remix starts a new history, unless I choose "Continue history" (own Pulse, options unchanged).

## 5a. Opening the app (Phase 2)
```
Open ─► QUEUE: all pending entries, soonest to expire first ─► answer / skip / leave (expires = missed)
     ─► DASHBOARD: Rhythm + public link ─► Pulse cards: this week vs last week
          ─► tap a card ─► Pulse details: full history, month / year blocks, scroll down
```
Each Pulse has a **slot** (when it expires) and a **reminder time** (when the bot messages me):
```
Slot       In the queue     Expires   Reminder: I can pick any time inside the slot
Morning    00:00 – 12:00    12:00     default 09:00
Midday     12:00 – 18:00    18:00     default 14:00
Night      18:00 – 23:59    23:59     default 21:00
All day    00:00 – 23:59    23:59     default 21:00, or e.g. 14:00
```
Pulses with the same reminder time arrive in one message. The queue works even with reminders off.

**Answer window**, per Pulse: end of slot (default) · end of day · 24 h · 48 h · 72 h. When it ends, the entry is missed and final. A larger window keeps it in the queue longer.
The queue can be closed without clearing it.

## 6. Community (Phase 2)
```
Library ─► browse by language / type, ranked by 30-day retention ─► open a Pulse ─► [Subscribe] or [Remix]
Sets    ─► starter Sets in onboarding; creator Sets via t.me/<bot>?startapp=pack_<code>
Publish ─► admin approves or rejects (with a reason) ─► in the Library, and locked
Subscribe ─► starts with the owner's slot, reminder, answer window and skip setting ─► I can change mine any time
Report  ─► admin review
```

## 7. Sharing (Phase 2)
```
Rhythm screen ─► [Share] ─► anonymous pixel image (mosaic + streak + % + @handle, no titles)
              ├─ shareToStory (image URL)
              └─ shareMessage (prepared inline message)
Profile ─► toggle "public profile" ─► /u/<handle> shows the Rhythm only
Pulse Map ─► always private (public Pulse Maps are a later idea)
```

## 8. Settings
Language · timezone · calendar (Gregorian / Jalali) · week start · digits · default reminder times · reminders on/off · slot, reminder and answer window per Pulse · theme · skip setting per Pulse · export data (Phase 2) · delete account (**Phase 1 in the bot**: `/settings → Delete my account`, confirm twice; erased at once, can't be undone; published Pulses lose my name and go to an admin to decide).

The streak shown in "Done ✓" and in the digest is the provisional streak (finalized plus live days), so it rises the same day.

## 9. Pro (Phase 3)
`/upgrade` or the TApp banner opens a Stars invoice (30-day subscription), then Pro unlocks the features you choose later. **Until then everything is free.** If Pro lapses, no data is lost.

## Open questions
1. Starter Sets: names and contents. A proposal will come in M5, with 3 Sets of 3–4 Pulses each in EN/FA/RU. Do you have preferred Pulses?
2. Should the "Done" message show the streak, or the day's completion %? [default: streak]
