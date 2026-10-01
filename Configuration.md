# Configuration

After [[Installation]], AI Proofreader is configured in three places:

| Where | What it controls |
|---|---|
| **Moodle's AI settings** (core) | Which AI provider answers requests |
| **AI Proofreader settings** | Default AI instructions, default grade level, image input, PII redaction |
| **AI Proofreader Report settings** | Report scope, surveys, Google Doc text retention, AI model label |

Settings for individual activities (instructions, grade level, minimum length, submission types) are covered on [[Creating an AI Proofreader Activity]].

---

## 1. Moodle AI Provider (core Moodle)

**Location:** *Site administration → General → AI → AI providers*

AI Proofreader sends its AI requests through Moodle's built-in AI subsystem (the **Generate text** action). Before using the plugin:

1. Enable an AI provider (OpenAI, Azure OpenAI, Ollama, or another provider plugin).
2. Open the provider's settings and make sure the **Generate text** action is enabled.
3. Test it, for example by asking an AI placement to generate text in a course.

> **Local models work well.** Districts that want student writing to stay on their own network can point Moodle at a locally hosted model (for example, through Ollama or an OpenAI-compatible server such as vLLM).

---

## 2. AI Proofreader Settings

**Location:** *Site administration → Plugins → Activity modules → AI Proofreader*

### Default AI instructions

The base proofreading philosophy and response format sent to the AI for **every** AI Proofreader activity on the site. Each activity's own assignment instructions and teacher-only "additional AI instructions" are added on top of this.

Use this to set the tone and format of feedback site-wide, for example encouraging rather than critical, or explaining errors rather than rewriting the student's work. Teachers don't need to repeat this guidance in every activity.

### Default grade level

Pre-fills the **Grade level** of a new activity. The default is set to the lowest grade among the students enrolled in the course. Teachers can always change it.

**Student grade level source** determines where each student's grade comes from:

| Option | How it works |
|---|---|
| **None** (default) | New activities always start at grade 9. |
| **Username** | Reads a two-digit graduation year at the start of the username (e.g., `27jsmith`). The school year rolls over on July 1. |
| **Custom profile field** | Reads the grade from a user profile field you choose. |

Grades below 3 are rounded up to 3.

### Image input (vision model)

**Off by default.** Moodle 4.5's AI subsystem can only send text. When this is turned on and an activity's instructions or Additional files contain images (PNG, JPEG, GIF, or WebP), AI Proofreader sends the prompt and the images directly to a vision-capable model.

| Setting | What to enter |
|---|---|
| Send images to the AI | Turn on to enable |
| Endpoint URL | An OpenAI-compatible **chat completions** URL |
| Model name | The vision model's name as your server expects it |
| API key | Optional; only if your endpoint requires one |
| Images per request | Maximum number of images sent with each request |

How it behaves:

- Images are resized to at most **1568 pixels** on the longest side.
- Activities **without** images still go through Moodle's AI subsystem as usual.
- If an image request **fails or times out**, the plugin falls back to a text-only request through Moodle's AI subsystem.
- Direct image requests **do not appear** in Moodle's AI usage reports.
- The endpoint's host **must not** be on Moodle's cURL blocked hosts list (*Site administration → General → Security → HTTP security*).

> Only images supplied by the **teacher** are sent. Images inside student submissions are not.

### PII redaction

**Off by default.** When enabled, a nightly scheduled task creates a de-identified copy of each draft and final submission that hasn't been processed yet. Personal names are replaced with placeholders, and emails, phone numbers, and addresses are replaced too. Historical and public figures are left alone.

- **Original submissions are never changed.** Redacted text is stored in separate fields.
- **Batch size** limits how many submissions of each type are processed per run, to control the load on your AI server.
- Redaction is AI-generated and **not guaranteed to be complete**. It can miss a name or occasionally over-redact. Always review redacted text before publishing student writing anywhere.

---

## 3. AI Proofreader Report Settings

**Location:** *Site administration → Plugins → Local plugins → AI Proofreader Report settings*

This page has two collapsible sections. Click a section heading to expand it.

### Report scope

The reports only include students in scope. A student is **in scope** when they are enrolled in either of two "management courses" whose course IDs you set here:

| Setting | Purpose |
|---|---|
| High School course ID | A course containing all high school students |
| Middle School course ID | A course containing all middle school students |

> **For other districts:** Set these to courses on your own site that contain the student populations you want to report on. Students not enrolled in either course (for example, elementary students) are left out of the reports. AI Proofreader itself still works for them.

### Survey & data settings

These settings control **AI Proofreader's** behavior. They're stored with AI Proofreader's configuration and are just edited here.

| Setting | Default | What it does |
|---|---|---|
| **Turn on student and teacher surveys** | Off | While off, no survey questions appear and AI Proofreader runs in feedback-only mode. When on, students complete a short survey before their final submission, and teachers complete one before saving a grade. |
| **Retain Google Doc text** | Off | The text of a pasted Google Doc link is always fetched briefly so the AI can process it. When this is off, the text is cleared afterward and only the link is kept. Turn it on if you need the submitted text for research or data export. |
| **Current AI model label** | Blank | A label for the AI model your site is currently using (e.g., "Llama 3.3 70B"). It's stamped onto each submission's feedback and comparison. |
| **Per-question controls** | All shown | For each of the 5 student questions, 6 teacher questions, and each side's free-text box: a show/hide checkbox and editable wording. Hidden questions are not asked and not collected. |

#### About the AI model label

Moodle's AI subsystem doesn't reliably report which model answered a request; it varies by provider. This label is the dependable record.

**Update the label whenever you change your AI provider or model.** It's applied when feedback is generated, so older submissions keep the label that was set at the time. This lets you compare results across models later.

---

## 4. Permissions

AI Proofreader Report adds two capabilities:

| Capability | Default | Grants |
|---|---|---|
| `local/aiproofreaderreport:view` | Manager, Site administrators | All report tabs and the data dictionary download |
| `local/aiproofreaderreport:export` | Site administrators only | The anonymized student data export |

Adjust these under *Site administration → Users → Permissions → Define roles* if other roles need report access.

---

## 5. Scheduled Tasks

**Location:** *Site administration → Server → Scheduled tasks*

| Task | Plugin | Default schedule | Purpose |
|---|---|---|---|
| Clean up stale data | AI Proofreader Report | Weekly, Sundays 2:00 AM | Removes submissions left behind by deleted activities or deleted users |
| PII redaction | AI Proofreader | Nightly (only if enabled) | Creates de-identified copies of submission text |

Make sure Moodle's cron is running regularly.

---

## 6. Google Drive (optional)

Students can submit from Google Drive in two ways:

- **Paste a link.** This works without any extra setup, but the Doc must be shared as **"Anyone with the link can view"** (or comment/edit). Privately shared Docs are rejected when the form is submitted.
- **Pick a Doc from Drive.** This needs Moodle's **Google Drive repository**, set up under *Site administration → Plugins → Repositories → Google Drive* with a Google OAuth 2 service. The Doc is downloaded as `.docx` through the student's own Drive connection, so no public sharing is needed.

---

## Quick Setup Checklist

- [ ] AI provider enabled with **Generate text** turned on
- [ ] Default AI instructions reviewed
- [ ] Student grade level source chosen
- [ ] Image input configured (or left off)
- [ ] Report scope course IDs set for your site
- [ ] Surveys turned on, if collecting research data
- [ ] Current AI model label filled in
- [ ] Cron running
- [ ] Google Drive repository enabled (optional)

---

← [[Installation]] · Back to [[Home]] · Next: [[Creating an AI Proofreader Activity]] →