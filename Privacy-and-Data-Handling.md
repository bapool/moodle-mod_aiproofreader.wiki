# Privacy and Data Handling

This page explains what data AI Proofreader stores, where student writing is sent, who can see it, and how it's removed. It's written for site administrators, IT staff, and district data privacy officers.

> This page describes how the plugin works. It isn't legal advice. Check your district's policies and applicable laws (such as FERPA, COPPA, and state student privacy laws) before using any AI tool with student data.

---

## Where Student Writing Goes

| Destination | When | What's sent |
|---|---|---|
| **Your Moodle AI provider** | Every draft, final version, and comparison | Assignment instructions, the teacher's additional AI instructions, the site's default AI instructions, and the student's writing |
| **Vision model endpoint** (optional) | Only when image input is turned on and the activity's instructions or Additional files contain images | The same prompt as above plus the teacher-supplied images |
| **Google** | When a student submits a Google Doc link | A request to Google to fetch the Doc's text |

**Student names are not included** in the AI prompts. However, students sometimes write personal details into their work, and that text is sent as written.

### Choosing an AI provider

AI Proofreader uses **whatever AI provider your site has configured** in Moodle. That choice determines where student writing is processed:

- **Hosted providers** (e.g., OpenAI, Azure OpenAI) send writing to that company's servers. Review the provider's data use terms, and whether it uses submitted data for training, before enabling it.
- **Locally hosted models** (e.g., through Ollama or vLLM on your own server) keep student writing on your network.

The optional vision endpoint is the **only** case where AI Proofreader contacts an AI service directly instead of going through Moodle. Those requests **don't appear** in Moodle's AI usage reports.

> Moodle's core AI subsystem may keep its own records of AI requests. Review your site's AI settings for how long those are kept.

### Read aloud

The **Read aloud** buttons use the student's **own browser** to speak the text. Nothing is sent to a server or an AI service.

---

## What Data Is Stored

All data is stored in your Moodle database. Nothing is stored outside your site.

| Data | Stored in | Notes |
|---|---|---|
| Activity settings, including instructions and AI instructions | `aiproofreader` | One row per activity |
| Draft and final text, formatted versions, Google Doc links | `aiproofreader_submission` | One row per student per activity |
| AI feedback, AI comparison, and the 1–5 "feedback followed" score | `aiproofreader_submission` | |
| AI model label | `aiproofreader_submission` | Which model produced the feedback and comparison |
| De-identified (redacted) text | `aiproofreader_submission` | Only if PII redaction is turned on |
| Student survey answers | `aiproofreader_studentsurvey` | Only if surveys are turned on |
| Teacher survey answers | `aiproofreader_teachersurvey` | Only if surveys are turned on |
| Grades and instructor comments | `aiproofreader_grade` | |
| Uploaded files | Moodle's file storage | Word uploads, Google Docs picked from Drive, and teacher Additional files |

The AI Proofreader Report plugin **stores no data of its own**. It reads AI Proofreader's tables.

The full field-by-field list is in the [database dictionary](https://github.com/bapool/moodle-mod_aiproofreader/blob/main/README.md#database-dictionary).

---

## Who Can See What

| Person | Can see |
|---|---|
| **Student** | Their own drafts, final versions, AI feedback, AI revision notes, grade, and comments |
| **Teacher** (in their course) | Everything students submit, plus the teacher-only 1–5 "feedback followed" score and student survey answers |
| **Manager / Site administrator** | Usage and survey reports across courses (`local/aiproofreaderreport:view`) |
| **Site administrator only** | The anonymized data export (`local/aiproofreaderreport:export`) |

Students never see the teacher's **Additional AI instructions** or the 1–5 "feedback followed" score.

---

## Data Minimization Options

| Setting | Default | Effect |
|---|---|---|
| **Retain Google Doc text** | Off | Text fetched from a pasted Google Doc link is cleared after AI processing. Only the link is kept. |
| **Surveys** | Off | No survey data is collected. |
| **Per-question survey controls** | All shown | Hidden questions aren't collected at all. |
| **PII redaction** | Off | When on, creates de-identified copies of writing for safer sharing. Originals are unchanged. |

### Known gap with Google Doc text

If a student submits a draft by Google Doc link but **never submits a final version**, the fetched text stays in the database even with retention off. Text is only cleared after the final comparison runs. It's removed when the activity, course data, or student account is deleted.

---

## Deleting Data

| Event | What happens |
|---|---|
| **Course reset** | All AI Proofreader submissions, surveys, and grades in the course are removed when the course is reset with user data. |
| **Activity deleted** | All data for that activity is removed. |
| **Weekly cleanup task** | Removes data left behind by deleted activities or deleted user accounts. Runs Sundays at 2:00 AM by default. |
| **Privacy request** | Handled through Moodle's Privacy API (see below). |

---

## Moodle Privacy API

AI Proofreader implements Moodle's **Privacy API**, so it works with Moodle's data privacy tools (*Site administration → Users → Privacy and policies → Data requests*):

- **Data export requests** include a user's submissions, feedback, survey answers, and grades.
- **Data deletion requests** remove that user's AI Proofreader data.
- **The plugin registry** (*Data registry → Plugin privacy registry*) lists what AI Proofreader stores and the external services it sends data to, including the AI provider, the optional vision endpoint, and Google Drive.

AI Proofreader Report declares that it stores no personal data.

---

## Backups

AI Proofreader supports Moodle **backup and restore**. If user data is included in a course backup, the backup file contains student writing, feedback, survey answers, and grades. Store and share backups accordingly.

---

## Recommendations for Districts

- **Review your AI provider's data terms**, or host a model locally if student writing must stay on your network.
- **Keep optional data collection off** unless you need it. Turn on surveys and Google Doc retention only for a defined purpose.
- **Use PII redaction plus a human review** before sharing any student writing outside the district.
- **Remind students** not to put personal details like addresses or phone numbers in their writing unless the assignment requires it.
- **Reset courses** at the end of the year to remove old data, unless you're keeping it on purpose.
- **Document your settings** in your district's data governance plan.

---

## Questions

Privacy questions or concerns about how the plugin handles data can be raised in [Issues](https://github.com/bapool/moodle-mod_aiproofreader/issues). **Please don't include any student information in your post.**

---

← [[Surveys and Research Data]] · Back to [[Home]] · Next: [[FAQ]] →