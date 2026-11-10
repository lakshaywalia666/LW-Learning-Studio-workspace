# Reusable formats

This folder contains the .lw JSON course schema, validator, and a theme example. No courses or topics are installed by default. Create or import courses in the app when you are ready.

## Cybersecurity & Hacking — beginner to research

Prepared 6 November 2026. `Cybersecurity-Full-Path.lw` is a separate, manually importable curriculum: 100 sections, 500 lessons, 100 section-project topics, 1600 tasks, 100 projects, 500 recall prompts and 600 self-assessments. Each lesson includes a concise explanation, a deeper-study checklist, practical work and a self-check. There are no required long checkbox lists or pre-completed tasks. This file is not bundled or installed into the app.

- `Cybersecurity-Syllabus.md`: full section and topic list, deeper-study checklists, project descriptions and official references.
- `Cybersecurity-Start-Here.md`: manual import, study workflow, scope and pacing.
- `Cybersecurity-Mastery-Evidence.md`: independent specialist and research evidence milestones.
- `Cybersecurity-Validation.json`: counts, file hash and application-model validation results.

The target includes advanced specialist work and independent research. Expert competence requires demonstrated unfamiliar work, meaningful contributions or replication and qualified peer review; the progress counter does not certify it. Most hands-on work needs a computer or an appropriate simulation. The included text works offline; external references require internet. No APK rebuild is needed.

Generic testing content is kept under ../Cyberpath/tests/fixtures and is excluded from runtime assets.

Topics may include optional `lessonMedia` entries: `{id, kind: "image" | "audio", name, dataURL}`. Use the builder to add them and export a portable course. Media uses embedded base64 PNG/JPEG/WebP/GIF or audio; the validator limits eight items per topic, 5 MB per file, and 9 MB total per course. Full .lw files must stay under 16 MB. Personal voice notes belong in workspace backups, not course exports.

PDF worksheets use `lessonMedia` entries with `kind: "pdf"` and a base64 `application/pdf` data URL. Topics may include `recall: {question, answer}` for an optional self-check. Private quick notes and recall responses remain in workspace backups.
