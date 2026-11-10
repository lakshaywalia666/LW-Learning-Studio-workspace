# LW Learning Studio 1.3.0 — offline planning and practice

This signed feedback build continues the approved 160-item catalogue: 44 items implemented, 2 partial and 114 planned. The entire catalogue is not finished. See [the rollout tracker](../../docs/ADDON-ROLLOUT.md).

Android 8 or newer is required; keep Android System WebView updated. Install `LW-Learning-Studio-1.3.0.apk` as an update over an earlier compatible version. Export a full backup first. Keep the existing installation and its data when updating. Fresh installations contain no courses, reminders, flashcards or test data.

## New in 1.3.0

1. Open **More → Learning → Time & deadlines → Availability**. Add weekly study windows. On Day, add an Activity or Busy block with a duration; overlapping blocks are labelled.
2. Create a **Deadline plan** for an existing course. Inspect its unfinished-task count, estimated minutes and suggested blocks. Busy periods subtract capacity. A shortfall is shown explicitly; you can revise the deadline/windows or save a partial plan. Plans are estimates, not recorded study time.
3. Under **Deadlines → Catch up / revise**, preview the new schedule before saving. Upcoming blocks from the earlier schedule move to Archive; past blocks remain. Open task shows one explanation. Open Study continues the course in its saved order.
4. Open **More → Library → Questions & tests**. Add multiple-choice, short-answer or numerical questions with subject/skill/difficulty and a review explanation. Numerical questions accept an inclusive range or an absolute tolerance. Units are case sensitive and are not converted.
5. Create a test from several subjects. Choose 0 for untimed practice or 1–240 minutes for a timed test. Answers save during entry; reload and confirm the same deadline and answers remain. A suspended test is finished at the next expiry check. Finishing freezes its answers and results.
6. In **Mistakes**, retry missed test questions or existing course exercises. Explanations and retry history remain. Old course attempts use current definitions when no historical snapshot exists; new attempts keep a review snapshot. Scenario, rubric and speaking results are labelled self-rated. Evidence links open the existing notebook page.
7. Export and restore a full backup; verify plans, availability, blocks, cards, questions, tests, mistakes and evidence. The restore preview shows the new data counts. Full backups include private practice; .lw course exports exclude it. Study completions/minutes remain independent.

## Earlier add-on workflows

1. Tap the floating **+** → Capture a thought. Save it to the inbox, then convert it into a notebook page or reminder. Try typing `Call Alex tomorrow at 6 pm`; inspect the parsed date before saving.
2. In **Reminders**, try Someday (no date, time or alert), list colours/priorities, Snooze and Find & organize. Under Lists, priority & repeat options, try a custom interval, selected weekdays, the last Friday, an end date, an occurrence limit or repeating relative to completion. Alert date can differ from due date.
3. Open **Week & agenda**, or More → Manage → Personal agenda. Desktop users can drag reminders between days. On a phone, open a reminder and edit its date. Bulk changes are in Find & organize. Calendar files currently exchange individual local-time events; recurring and time-zone-specific imports explain that conversion is required.
4. Open **More → Library → Flashcards**. Create a deck and a question/answer card, or a Fill the gap card using `{{hidden words}}`. Add optional hint lines. Reveal the answer and choose a recall rating. This has its own schedule and never completes a Study task or logs time.
5. Open a note → **More page actions**. Save a text/structure template, create a new page from it, pin the page or inspect pages linking here. Media and linked pages remain with the original page.
6. In the course builder, try **Paste a topic table** with two columns: Title and Explanation. Spreadsheet cells and quoted CSV are supported. Review before adding. Save a lesson template and reuse it. **Save course** commits the draft to the installed course; `.lw` export remains separate from private notes, reminders and cards.
7. Use Quick actions → **Customize Home** to reorder/hide cards and choose the opening screen. Where I stopped preserves the existing resume behavior. Pin a note or course, inspect favourites/recent, and save a global search. Personal reminder content is now searchable.
8. Open the daily briefing, save a reflection and optionally move selected unfinished personal reminders to tomorrow. During Study, Park a distraction returns to the current task after saving the thought.
9. Long-press the Android launcher icon for **New reminder**, **Quick note** or **Study**. The app has LW launch artwork plus adaptive and monochrome icon variants.
10. In the inbox or Quick actions, open **Feedback**. Preview and export a report. Diagnostics are optional and exclude course, note and reminder content unless you write it into the report yourself. Nothing is sent automatically.
11. Export a full backup. It includes the selected profile's inbox, templates, flashcards, reflections and Home preferences. Optional sync keeps recent-navigation history local; real content changes still participate in sync.

## Android alerts

Phone alerts require notification permission. Optional Precise timing opens Android's alarm access screen; flexible scheduling remains supported without it. Snooze changes the next alert while retaining the due date. Only the active profile schedules personal alerts. Real-phone battery/OEM timing still needs testing. Existing notification controls are described in [Android alarm guidance](https://developer.android.com/develop/background-work/services/alarms).

## Validation

- 214 automated tests passed, including private backup/export boundaries, recurrence, snooze, atomic bulk changes, capture recovery, Home preferences, flashcard schedules, templates, CSV and sync metadata.
- 51 JavaScript modules parse; the route inventory matches 46 screens.
- All 46 routes rendered at 393 px without app console errors, boot errors or horizontal overflow. New time-block, availability, question-bank and result views also fit at 320, 768 and 1200 px; earlier key-screen size checks remain valid.
- Browser checks covered capture-to-note, date preview, custom repeats, search/snooze, saved-search reuse, Home order/startup, course-aware favourites, cloze/hints/recall, note/lesson templates, multiline table import, feedback export and one-task Study.
- Android 15 emulator checks passed in flexible and precise modes: offline assets/startup, notification posting/cancellation, snooze and separate alert-date scheduling, adaptive icons, launcher shortcut extras, profile/file isolation, revision guards and preservation of the primary workspace. The test invokes notification delivery directly; long-duration Doze delivery needs a phone check.
- Signing, alignment, version and all 274 offline assets are checked by the builder. Test helpers, signing keys and user data are excluded.

Please report the phone model, Android version, actions taken, expected result and actual result. Real-phone permissions, keyboards, microphone, file providers, widgets, alert timing and sustained motion remain feedback items. The user deferred AI services, shared groups and a hosted course library; none has been configured or deployed.

Build: 1.3.0, code 6. Checksum and build metadata are beside the APK. Earlier builds are retained.

SHA-256: `954999ee34b565d79aa16154f92a6a110ed2829e2a6396631e89345c247f80e6`. APK size: 4,677,381 bytes.
