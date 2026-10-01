# AI Proofreader for Moodle (mod_aiproofreader)

Welcome to the AI Proofreader wiki. This is the place to learn how the plugin works, share how you're using it, and discuss ideas, questions, and improvements with other Moodle users.

> **Plugin type:** Activity module (`mod_aiproofreader`)
> **Moodle version:** 4.5+
> **License:** [GNU GPL v3 or later](https://github.com/bapool/moodle-mod_aiproofreader/blob/main/LICENSE)
> **Author:** Brian Pool, National Trail Local Schools

---

## What is AI Proofreader?

AI Proofreader is a Moodle activity that gives students **formative AI feedback on their writing before they turn it in**. It works like a familiar Assignment, but adds a draft-and-revise cycle:

1. The teacher writes the assignment instructions (these also guide the AI).
2. The student submits a **draft**.
3. The AI returns feedback in two parts: **Grammar and Spelling** and **Assignment Specifics**.
4. The student revises and submits a **final** version.
5. The AI compares the draft, the feedback, and the final version to show **whether the student used the feedback**.
6. The teacher sees everything side by side and enters the grade.

The AI gives **feedback only**. It never assigns a grade. Grading stays with the teacher.

---

## Key Features

- **Draft → feedback → final workflow.** The activity isn't marked "submitted for grading" until the student completes the final submission.
- **Flexible submission types.** Students can use online text, a Word upload, or Google Drive (paste a link or pick a Doc from Drive). They can choose a different type for the draft and the final.
- **Reading-level-aware feedback.** Teachers pick a grade level (3–12) with a target Lexile, and feedback is written at or below that level.
- **Teacher-controlled AI instructions.** The assignment instructions plus an optional teacher-only "additional AI instructions" field guide the feedback. No rubric is required.
- **Site-wide default AI instructions** set the overall proofreading tone and format.
- **Minimum length setting** (3 sentences up to 10 paragraphs) for drafts.
- **Image support (optional).** Images in the instructions and Additional files can be sent to a vision-capable model.
- **Revision comparison** shows the teacher how the student responded to the feedback.
- **Formatted grading view** that preserves the student's formatting (e.g., MLA).
- **Return to draft** lets a teacher send a final submission back for revision.
- **Point grading or no grade.** Use points sent to the gradebook, or grade type "None" for review-only activities.
- **Optional student and teacher surveys** (1–5 scales plus open responses) for research and program evaluation. Off by default.
- **Assignment Import** converts an existing Assignment into an AI Proofreader activity.
- **Read aloud** buttons on feedback for accessibility.
- **Privacy tools**, including the Privacy API, optional nightly PII-redacted copies of submission text, and configurable retention of Google Doc text.
- **Full backup/restore and course reset support.**

---

## Requirements

- Moodle **4.5** or later
- A configured **Moodle AI provider** (Site administration → AI). The plugin works with locally hosted models as well as hosted providers.
- The companion plugin **[local_aiproofreaderreport](https://github.com/bapool/moodle-local_aiproofreaderreport)** (required, see below)
- *(Optional)* An OpenAI-compatible **vision model endpoint** for image input
- *(Optional)* The Moodle **Google Drive repository** for picking Docs from Drive

---

## Companion Plugin: AI Proofreader Report

**[local_aiproofreaderreport](https://github.com/bapool/moodle-local_aiproofreaderreport)** is the required site-admin companion plugin. It provides:

- Usage overview by teacher, course, and AI model
- Student and teacher survey results by question
- Date-range completion counts per teacher (e.g., for stipends)
- A data dictionary export and an anonymized data export
- Site-wide survey and data-retention settings

---

## Getting Started

- [[Installation]]
- [[Configuration]] (AI provider, default AI instructions, vision settings)
- [[Creating an AI Proofreader Activity]]
- [[Student Guide]]
- [[Teacher Grading Guide]]
- [[Surveys and Research Data]]
- [[Privacy and Data Handling]]
- [[FAQ]]
- [Changelog](https://github.com/bapool/moodle-mod_aiproofreader/blob/main/CHANGELOG.md)

*(Pages are being added over time. If a link is empty, it's on the to-do list. Suggestions welcome.)*

---

## How to Participate

| I want to… | Go here |
|---|---|
| Report a bug | [Issues](https://github.com/bapool/moodle-mod_aiproofreader/issues), please include your Moodle version, plugin version, and AI provider |
| Suggest a feature | [Issues](https://github.com/bapool/moodle-mod_aiproofreader/issues) with the label **enhancement** |
| Ask a question or share how you use it | [Discussions](https://github.com/bapool/moodle-mod_aiproofreader/discussions) |
| Report a problem with the reporting plugin | [local_aiproofreaderreport Issues](https://github.com/bapool/moodle-local_aiproofreaderreport/issues) |
| Contribute code | [Fork the repo](https://github.com/bapool/moodle-mod_aiproofreader/fork) and open a pull request. Code must follow the [Moodle coding style](https://moodledev.io/general/development/policies/codingstyle) and pass `moodle-plugin-ci` checks. |

### Please do not post student data

When sharing examples, screenshots, or logs, **remove student names and any other personally identifiable information.** Never post real student writing without permission.

---

## Project Background

AI Proofreader was developed at National Trail Local Schools (Ohio) as part of the K-12 AI Infrastructure Program grant. It focuses on formative writing feedback in ELA, Science, and Social Studies for grades 5–12, though it works for any grade from 3–12.

---

## Links

- **Source code:** https://github.com/bapool/moodle-mod_aiproofreader
- **Companion report plugin:** https://github.com/bapool/moodle-local_aiproofreaderreport
- **Moodle plugins directory:** https://moodle.org/plugins/mod_aiproofreader
- **README** (includes the full database dictionary): https://github.com/bapool/moodle-mod_aiproofreader/blob/main/README.md