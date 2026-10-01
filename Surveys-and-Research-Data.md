# Surveys and Research Data

AI Proofreader can collect **student and teacher survey responses** and other data about how the AI feedback is used. This is helpful for program evaluation, grant reporting, and research on AI writing feedback.

Everything on this page is **optional**. With surveys off (the default), AI Proofreader works as a feedback-only tool.

---

## Turning Surveys On

**Location:** *Site administration → Plugins → Local plugins → AI Proofreader Report settings → Survey & data settings*

Check **Turn on student and teacher surveys** and save.

When surveys are on:

- **Students** answer a short survey **after reading their feedback** and **before their final submission** is accepted.
- **Teachers** answer a short survey **before a grade is saved**.

When surveys are off, no questions appear and no survey data is collected.

> **Plan ahead.** Survey responses are only collected while surveys are on. Turn them on **before** the period you want to study. There's no way to collect them afterward.

---

## The Survey Questions

Rating questions use a **1 (Low) to 5 (High)** scale.

### Student survey

| # | Default question | Answer type |
|---|---|---|
| 1 | Was the overall feedback useful? | 1–5 |
| 2 | Was the assignment-specific feedback useful? | 1–5 |
| 3 | Did you use the feedback to improve your submission? | 1–5 |
| 4 | Which feedback category helped more? | Grammar / Assignment / Both |
| 5 | How confident are you in your final version compared to your draft? | 1–5 |
| — | What did the AI feedback miss? | Optional free text |

### Teacher survey

| # | Default question | Answer type |
|---|---|---|
| 1 | Was the overall feedback useful? | 1–5 |
| 2 | Was the assignment-specific feedback useful? | 1–5 |
| 3 | Did the student use the feedback? | 1–5 |
| 4 | Was the feedback followed? | 1–5 |
| 5 | Did the AI help scaffold the student? | 1–5 |
| 6 | Was the AI feedback accurate for this assignment? | 1–5 |
| — | Concerns about the AI feedback | Optional free text |

### Customizing questions

In the same settings section, each question (and each free-text box) has:

- A **show/hide** checkbox. Hidden questions aren't asked **and aren't collected**.
- An **editable wording** field. The original wording is the default, and you can change it back at any time.

> **Changing wording mid-study?** Responses are stored by question number, not wording. If you reword a question partway through a study, note the date so you can account for it in your analysis.

---

## Viewing Survey Results

**Location:** *Site administration → Reports → AI Proofreader Report*

| Tab | Shows |
|---|---|
| **Student Survey** | Average score and response count per question, plus which feedback category students found more helpful |
| **Teacher Survey** | Average score and response count per question |

Both tabs share a filter bar: **course, teacher, grade level, group,** and **date range**.

Averages only count questions that were actually answered. A hidden question isn't counted as zero.

Reports include only students in the **report scope** set in the plugin's settings. See [[Configuration]].

---

## Other Research Data

Along with the surveys, every completed submission records:

| Data | Description |
|---|---|
| **Draft and final text** | The student's writing at each stage |
| **AI feedback** | The *Grammar and Spelling* and *Assignment Specifics* feedback |
| **AI comparison** | The narrative and the 1–5 "feedback followed" score |
| **Changed or not** | Whether the final differs from the draft |
| **Grade level** | The activity's target grade and Lexile |
| **AI model label** | Which AI model generated the feedback and the comparison |
| **Timestamps** | When the draft, feedback, final, and grade happened |

### AI model tracking

Fill in **Current AI model label** in the plugin's settings, and **update it whenever you change AI models**. Each submission keeps the label that was set when its feedback was generated. This lets you compare student and teacher ratings across different models, for example from one quarter to the next.

The **Overview** tab shows which model or models were used for each activity.

### Google Doc text retention

When students submit by **pasting a Google Doc link**, the Doc's text is fetched so the AI can read it, then **cleared afterward** unless **Retain Google Doc text** is turned on. Only the link is kept.

**If you need the actual writing for research, turn this on before collecting data.** A link alone isn't usable research data, since students can later edit or delete the Doc.

---

## Protecting Student Privacy

### PII redaction

**Location:** *Site administration → Plugins → Activity modules → AI Proofreader*

When turned on, a nightly task creates a **de-identified copy** of each submission's draft and final text. Names, emails, phone numbers, and addresses are replaced with placeholders. Historical and public figures are left alone. The original text is never changed.

> **Redaction is AI-generated and not guaranteed to be complete.** Always have a person review redacted writing before releasing it outside your district. Each submission stores a count of placeholders added, which helps with spot-checking.

### Anonymized export

**Location:** *AI Proofreader Report → Anonymized Export* tab (site administrators only)

The anonymized export produces de-identified student data for research or sharing with outside partners:

- Students are identified only by an **anonymous ID**, never by name.
- The export uses the **redacted** text, not the original.
- A **field picker** lets you choose which columns to include. Columns that could identify a student are **excluded by default**.
- An **opt-out roster** can be imported to exclude students whose families declined to take part.

### Data dictionary

The **Data Dictionary** tab provides a downloadable CSV describing every field the reports use. The full database dictionary is at the end of the plugin's [README](https://github.com/bapool/moodle-mod_aiproofreader/blob/main/README.md#database-dictionary).

---

## Research Checklist

- [ ] Get any required approvals and notify families according to your district's policies
- [ ] Set up a process for families to opt out, and import the opt-out roster before exporting
- [ ] Set **report scope** to the student groups in your study
- [ ] Turn on **surveys** and review the question wording
- [ ] Turn on **Retain Google Doc text** if you need the submitted writing
- [ ] Fill in the **Current AI model label**
- [ ] Turn on **PII redaction** if you'll be sharing student writing
- [ ] Review redacted text by hand before releasing it

---

## Questions or Ideas?

If you're using AI Proofreader for research, we'd love to hear about it. Share your experience in [Discussions](https://github.com/bapool/moodle-mod_aiproofreader/discussions).

---

← [[Teacher Grading Guide]] · Back to [[Home]] · Next: [[Privacy and Data Handling]] →