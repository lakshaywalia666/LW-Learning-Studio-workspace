> Final audit, 4 November 2026: 309 tests pass; 89 application modules parse; 19 Android sources build; 403 assets match the QA APK. Android15 emulator checks pass in flexible/precise modes and in-place data retention passes. Source studio35 / raw-v19. The catalogue remains124 implemented source items,8 partial,28 planned. [Final audit and limits](FINAL-RELEASE-AUDIT.md). The internal QA APK is not a promoted release; the previous shared1.3.0 remains unchanged.

> Current phone-test build: **1.4.0/build 7**, studio46/raw-v30. 322 tests and Android 17 checks pass; final phone testing remains. See [OFFLINE-COMPLETION-1.4.0.md](OFFLINE-COMPLETION-1.4.0.md) and [PHONE-TEST-1.4.0.md](PHONE-TEST-1.4.0.md). The older entries below are historical.


# Empty app development handoff

## Latest source — 6 November 2026 — direct task entry

User requested removing the `.lw` file workflow and adding easy single/bulk task entry first. Implemented in source studio47 / raw-v31. Normal onboarding, course chooser, builder, settings and course tools no longer advertise course-file import/export/signing. Legacy validators, native incoming readers and full backups remain compatible; no existing user course or progress was erased. No paid hosting, online backend or external service was configured.

Simple builder now offers Add task and Paste a list with section/minutes, read-only parsed preview, edit/back, inline line-number errors and direct course save. Mixed bullets/numbers, optional explanation after a colon, spaced pipe and spreadsheet tabs are accepted. Parser validates a whole batch before mutation. New simple entries have one activity, stable IDs and no checkbox items. Lists show the first 50 matching rows with search/Show more. Detailed multi-activity courses and secondary study tools remain available. Full guide/evidence: SIMPLE-TASK-ENTRY.md.

330 tests and 96 module syntax checks pass. Browser verification in disposable localhost:14334: single task → Done → bulk preview/edit/add three → reload preserved 1/4 completion and next task. Invalid-line input adds nothing and reports inside the dialog. No horizontal overflow at 320/393 pixels; no console errors. Preview left open at http://localhost:14334/#/builder. Screenshot work/task-entry-preview.png. Existing 1.4.0 Phone Test APK is unchanged; these are source/preview changes, not a new APK release. Earlier handoff entries below are historical.

## Active request and current release — 3 November 2026 — 1.3.0

Continue the approved 160 additions. Current ledger: 44 implemented, 2 partial, 114 planned. The user explicitly chose to defer AI services, shared groups and the online course library and continue offline work. Do not configure services, reuse cancelled SSH/GTSC credentials, erase old records or claim all catalogue items are finished. No subagents unless explicitly authorized by the user or applicable instructions.

1.3.0 / code 6 adds planning.js/planning-ui.js/planning.css and assessments.js/assessments-ui.js/assessments.css. Assets studio26 / raw-v10. More → Learning → Time & deadlines; More → Library → Questions & tests. Day and week agendas show time blocks; generated task links open one explanation. Study retains one expandable task and Done.

learning.planning stores weekly availability, time blocks and deadline plans with a revision. Preview hashes pending tasks and rejects changed schedules/coursework. It subtracts manual busy periods, merges overlapping windows, never fabricates completed work, shows unscheduled minutes, preserves past blocks and archives replaced upcoming blocks. Deadlines span up to 730 days. Automatic current-day suggestions begin at least five minutes ahead.

learning.assessments stores private questions and up to 200 saved tests with frozen question/answer-key snapshots. Answers persist during input. One active test per profile, 1–50 questions, 0–240 minutes. Timer deadlines survive restart and are checked on foreground/resume. Mistakes include tests and old course exercises; new exercise attempts carry reviewSnapshot, while old attempts use available definitions. Self-rated exercise practice is labelled as such. Full backups include both models; .lw exports exclude both. Restore preview includes new data counts.

214 tests, 51 module parse checks, 46 route checks and new 320/768/1200 px layouts pass. Android 15 checks pass in flexible/precise modes after upgrading the existing package. Keep package/signing IDs. The final artifact and checksum are in outputs/releases; QA.md and TESTING.md describe coverage and physical-phone limitations. Source checkpoints: work/before-160-addons-20261103 and work/after-addons-batch1-20261103.

Remaining catalogue definitions are in FEATURE-IDEAS-2026-11-03.md. Update feature-implementation.json and ADDON-ROLLOUT.md only when real workflows are implemented. Partial items are full recurring/time-zone ICS (28) and whole-library indexing/virtualization (145).

## Previous checkpoint — 3 November 2026 — 1.2.0

The user approved all 160 ideas in FEATURE-IDEAS-2026-11-03.md. This is an ongoing staged rollout, not a completed 160-feature release. The first batch implements 35 items; 3 are partial and 122 remain planned. See ADDON-ROLLOUT.md and feature-implementation.json. Continue the remaining authorized work without asking for permission again. The user chose to decide on AI services, shared groups and the online course library later and explicitly requested continuing offline features. No external service or deployment is configured. Never use the cancelled SSH/GTSC details.

Version 1.2.0 (code 5) adds capture.js/capture-ui.js/capture.css, schedule.js and practice-tools.js/practice-ui.js. Primary tabs remain Home, Study, Reminders, Notes and More. Inbox/agenda are in More → Manage; Flashcards is in More → Library. Quick Add is available throughout. Existing progress, package, signing identity, profile IDs and file paths remain intact. Fresh installs are empty. Assets use studio25 / raw-v9. The checkpoint is work/before-160-addons-20261103.

Profile-scoped learning.capture stores inbox, favourites, local recent destinations, saved searches, Home preferences and daily reflections. learning.practice stores decks/cards and text page/lesson templates. Full backups cover both; .lw exports exclude private data. Recent navigation is excluded from sync fingerprints and outgoing content and preserved locally on a sync receive. New real captures, reminders, card ratings and templates remain sync content. Validators must keep old workspaces compatible.

Reminders add natural-date preview, custom interval/weekdays/monthly-position rules, count/date endings, completion-relative repeats, independent alert dates, snoozing, list colours/priorities, Someday and atomic bulk updates. Agenda supports week/list views, desktop drag and explicit phone date edits. ICS is partial: individual local-time events round-trip, while recurrence and time zones are explicitly rejected on import. Native PersonalReminders honors snooze/alertDate; it still notifies only the active profile. Android has adaptive/monochrome LW icons and three manifest shortcuts. getVersion reads the installed package metadata.

192 tests and 47 module syntax checks pass; inventory matches 44 screens. Browser checks cover the new workflow and every route at 393 px; key new routes fit 320/768/1200 px. Android 15 notification/storage/icon/shortcut checks are run in flexible and precise modes. Physical-phone timing, permissions/providers, widgets, keyboard variations and sustained performance still need tester feedback. See QA.md and outputs/releases/TESTING.md for the final evidence. Previous APKs are retained.

## Previous release — 3 November 2026 — 1.1.0

Version 1.1.0 (code 4) is the current signed Android feedback APK. It adds Settings → Customize and a separate Reminders tab. Primary navigation is Home · Study · Reminders · Notes · More; Worlds remain in More → Library and the Home shortcut. Existing package, signing identity, profile IDs, course progress and storage paths are retained. New installs remain empty.

The new modules are design.js, reminders.js, organizer-ui.js and organizer.css. Assets use studio24 / raw-v8. Per-profile design lives in learning.design; personal items live in learning.organizer and never write study progress, minutes or forest rewards. Both are validated and included in full backups, excluded from portable course exports. Old workspaces receive empty/default values. Reminders support a month calendar, selected dates, timed alerts, recurrence anchors, protected Undo, and recoverable archive/restore. Lists render 40 items at a time. The checkpoint is work/before-design-reminders-20261103-112220.

PersonalReminders.java schedules notifications for the active profile only. Android notification permission and optional Precise timing access are requested by explicit controls. Flexible alarms remain available when exact access is off. Completion, edits, profile switches, resume, boot and clock/timezone changes reconcile the personal alarm plan. Existing study reminders, backups and widgets remain separate.

163 automated tests and 42 module syntax checks pass; route inventory matches 41 screens. All 41 routes rendered at 393 px without app console errors or overflow. Key routes fit at 320/393/768/1200 px, with Compact and Large controls also checked. Browser workflows covered design preview/save/reload/reset, reminder repeats/Done/Undo/archive, profiles, backups, a 1,000-item restored list and independent single-task Study. Final-build Android 15 instrumentation passed in both flexible and precise alarm modes, including actual notification posting/cancellation, alarm rescheduling, offline assets, profile/file isolation and primary workspace preservation. Physical-phone battery/OEM timing, permissions, keyboards, providers, widgets and sustained performance remain tester checks. See outputs/releases/TESTING.md and QA.md.

## Previous release — 3 November 2026 — 1.0.2

Version 1.0.2 (code 3) is the current signed Android feedback APK. It adds the iPhone-inspired interface, liquid glass controls, floating tab navigation, bottom sheets, coordinated motion and the sizing pass requested by the user. Fresh installs use Pearl; stored themes, course IDs, progress, profiles and file paths are retained. The normal 4317 workspace was left without test content and shown in Pearl.

The new files are app-home.js, app-motion.js, mobile-app.css and liquid-glass.css. Assets use studio23 / raw-v7. Keep reading surfaces solid and preserve the reduced-motion, high-contrast and large-target preferences. Notebook recording and notebook-to-course creation now live in More page actions. See [INTERFACE.md](INTERFACE.md) for sizing, motion, recovery and validation details. The pre-redesign checkpoint is work/before-iphone-ui-20261103-102416.

150 tests and 39 JavaScript syntax checks pass. All 39 routes rendered at 393 px; six key routes also fit at 320, 768 and 1200 px. Android 15 emulator installation and native storage/profile checks pass. Real-phone permissions, keyboard/provider behavior, notifications, widgets and sustained performance remain tester feedback items. The current APK and checksum are in outputs/releases; the prior 1.0.1 artifact remains available.

## Previous release — 2 November 2026

The signed, non-debuggable 1.0.1 APK (version code 2) is in `outputs/releases`, with tester instructions, SHA-256 and build metadata. This release keeps the original application identity/signing key and all internal profile/storage identifiers. UI copy uses Profiles, My profile, and Open my studio. An old default Learner placeholder is cleared without changing learning records or requiring setup again.

Current assets use studio21 / raw-v6. Validation: 150 tests, 37 module syntax checks, 39 rendered browser routes, Android 15 emulator installation/cold launch, and native storage/profile instrumentation checks passed. Physical-phone permissions, pickers, reminder delivery, widgets and sustained performance remain tester checks. See `outputs/releases/TESTING.md` and the latest section of QA.md. The historical entries below describe earlier checkpoints.

Updated 1 November 2026. The user wants to build the app first and add courses and topics later.

- No built-in courses, topics, workbook, progress, personal exports, or old APKs belong in the active app.
- Keep the reusable UI, notebook, five worlds, settings, course builder/import, backup engine, and native integrations.
- Zero courses is a supported workspace state. Never create a dummy or sample course during boot.
- `workspace.js` creates and validates empty workspaces. `empty-studio.js` provides an ephemeral rendering context; it is never enrolled or exported as a course.
- Onboarding can finish with a name alone using **Open my studio**. Courses can be created or imported later.
- Browser storage is `lw-studio-raw-v1`, with a separate recovery key/channel. Android uses `studio-workspace.json`, `studio-library`, and `studio-recovery`. Existing learning records are not automatically loaded or erased.
- App source is `outputs/Cyberpath/public`; Android Java source is `outputs/Cyberpath/android`. Existing internal package/format identifiers are retained.
- Generic course fixtures live only in `tests/fixtures` and are not runtime content.
- Full backups must round-trip an empty workspace, notes, shared settings, and later-created courses. Restore validation must not change the live catalog before confirmation.
- Historical reference files are preserved separately at `C:/PROJECTS/LW-Learning-Studio-archive-2026-11-01`. Do not restore old scripts or APKs over this source.
- Run `node tools/run_tests.mjs` after changes and verify onboarding, empty navigation, reload, notes, and later course creation in a disposable browser origin.
- Flutter is not implemented. Do not describe the current JavaScript/Java app as Flutter. Android-device behavior and new APK packaging still require separate validation.


## Simple Study and course creation — 1 November 2026

The user requested one task at a time instead of a long checklist on the Done screen. Study now renders one pending task in a collapsed card; tapping it reveals only its learning explanation. Done calls finishWorkStep and completes that task alone, advances to the next required task, and keeps progress linked to Today, stairs, summaries and all five worlds. Undo applies to the last task. Detailed tracking remains in the secondary tools.

Course creation accepts a name and optional plain topic lines. A line can be just a title, or `Title: What to learn`. simple-course.js creates stable IDs, one task per topic, and the portable .lw structure. The builder defaults to a simple topic name/explanation editor; the detailed editor remains optional. Save & export commits course edits before downloading the .lw file.

Explicit workspace restores flush current edits, wait for saves, dispose old UI timers and mark a notebook restore boundary. Earlier local note drafts cannot overwrite the restored notebook. Page-snapshot restores discard the matching stale draft and receive a fresh edit timestamp.

App assets use studio18. Android workspace/library writes check UTF-8 byte size before writing; native compilation and device behavior still need verification. No new APK has been produced.

## All requested upgrades — 2 November 2026

See [UPGRADES.md](UPGRADES.md) for all fifteen controls. New modules are upgrades.js (shared preferences and rules), upgrade-markup.js, upgrades-ui.js, streaks.js, voice-recorder.js and sync-client.js. The controller is initialized once with live workspace getters, survives restores, and is called by the app’s one-second timer. ensureUpgrades keeps object references stable. Preference and progress changes use the existing save/revision engine.

Optional sync uses tools/sync-server.mjs, AES-GCM snapshots, derived room/auth identities, optimistic remote revisions, and explicit conflict choices. Pairing lives only in device-local storage. Sync receive uses the same validated restore path with a local restore point, draft flushing and native size checks. Device reminders/backup preferences remain local. No remote deployment is configured.

Android adds audio-capture permission handling limited to its trusted asset origin and the requested audio resource, configurable widget modes/actions, and an allowlisted HTTPS sync endpoint. Java source compiles with JDK 17 against android-35/android.jar. No new APK has been generated; physical-device validation remains pending. The source checkpoint is work/before-all-upgrades-20261102.

The completed upgrade source uses studio19 and shell cache raw-v4. Final validation is recorded in QA.md (132 tests and 39 browser routes).

The downloaded Windows JDK is kept outside the app at C:/PROJECTS/LW-Learning-Studio-Windows-Toolchain-2026-11-02/jdk-17.0.20.1+1, so development tooling does not bloat the active app folder.

## Study features and profiles — latest state

The eight further requests are implemented in study-features.js, study-features-ui.js, study-features.css and profiles.js. Assets use studio20 / raw-v5. The original default learner retains existing database and file paths. Other learners have separate databases/files/prefs; ACTIVE_PROFILE is fixed per page and pinned in session storage. Profile selection waits for recordings, drafts, saves and sync, then reloads. Native storage calls include the expected profile ID and refuse mismatches. ProfileFiles.java keeps a native registry copy and per-learner folders.

Study deferrals and optional focus keys live in course state and do not complete tasks. Quick notes and recall attempts live in learning data and are excluded from .lw content. PDF worksheets are embedded course media, opened as deduplicated local reading assets. Course builder exports always preview quality findings; errors block export, suggestions can be accepted. Full-screen Study is transient and leaves on navigation.

148 tests, 36 app module syntax checks, all 39 browser routes, and Android Java compilation pass. Physical Android validation remains pending. The prior source checkpoint is work/before-study-profiles-20261102. See STUDY-PROFILES.md and QA.md.
