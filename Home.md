# AI Proofreader for Moodle (mod_aiproofreader)

Welcome to the AI Proofreader wiki. This is the place to learn how the plugin works, share how you're using it, and discuss ideas, questions, and improvements with other Moodle users.

> **Plugin type:** Activity module (`mod_aiproofreader`)
> **Moodle version:** 4.5+
> **License:** GNU GPL v3 or later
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

The AI gives **feedback only**. It never assigns a score. Grading stays with the teacher.

---

## Key Features

- **Draft → feedback → final workflow.** The activity isn't marked "submitted for grading" until the student completes the final submission.
- **Flexible submission types.** Students can use online text, a Word upload, or Google Drive (paste a link or pick a Doc from Drive). They can choose a different type for the draft and the final.
- **Reading-level-aware feedback.** Teachers pick a grade level with a target Lexile, and feedback is written at or below that level.
- **Teacher-controlled AI instructions.** The assignment instructions plus an optional teacher-only "additional AI instructions" field guide the feedback. No rubric is required.
- **Site-wide default AI instructions** set the overall proofreading tone and format.
- **Image support (optional).** Images in the instructions and teacher-attached files can be sent to a vision-capable model.
- **Revision comparison** shows the teacher how the student responded to the feedback.
- **Optional student and teacher surveys** (1–5 scales plus open responses) for research and program evaluation.
- **Assignment Import** converts an existing Assignment into an AI Proofreader activity.
- **Read aloud** buttons on feedback for accessibility.
- **Privacy tools**, including the Privacy API, optional nightly PII-redacted copies of submission text, and configurable retention of Google Doc text.
- **Full backup/restore and course reset support.**

---

## Requirements

- Moodle **4.5** or later
- A configured **Moodle AI provider** (Site administration → AI). The plugin works with locally hosted models as well as hosted providers.
- *(Optional)* An OpenAI-compatible **vision model endpoint** for image input
- *(Optional)* The Moodle **Google Drive repository** for picking Docs from Drive

---

## Companion Plugin

**AI Proofreader Report (`local_aiproofreaderreport`)** is an optional site-admin reporting plugin. It provides:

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
- [[Changelog]]

*(Pages are being added over time. If a link is empty, it's on the to-do list. Suggestions welcome.)*

---

## How to Participate

| I want to… | Go here |
|---|---|
| Report a bug | [Issues][([your repo URL]/issues)](https://github.com/bapool/moodle-mod_aiproofreader/issues), please include your Moodle version, plugin version, and AI provider |
| Suggest a feature | [Issues]([your repo URL]/issues) with the label **enhancement** |
| Ask a question or share how you use it | [Discussions]([your repo URL]/discussions) |
| Contribute code | Fork the repo and open a pull request. Code must follow the [Moodle coding style](https://moodledev.io/general/development/policies/codingstyle) and pass `moodle-plugin-ci` checks. |

### Please do not post student data

When sharing examples, screenshots, or logs, **remove student names and any other personally identifiable information.** Never post real student writing without permission.

---

## Project Background

AI Proofreader was developed at National Trail Local Schools (Ohio) to support formative writing feedback in grades 5–12 across ELA, Science, and Social Studies. 

---

## Links

- **Source code:** (https://github.com/bapool/moodle-mod_aiproofreader)
- **Moodle plugins directory:** (https://marketplace.moodle.com/plugins/4007)
- **README** (includes the full database dictionary): [link to README.md]
