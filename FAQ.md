# Frequently Asked Questions

Can't find your answer? Ask in [Discussions](https://github.com/bapool/moodle-mod_aiproofreader/discussions) or report a problem in [Issues](https://github.com/bapool/moodle-mod_aiproofreader/issues).

**Jump to:** [General](#general) · [For administrators](#for-administrators) · [For teachers](#for-teachers) · [Feedback quality](#feedback-quality) · [Contributing](#contributing)

---

## General

### What is AI Proofreader?
A Moodle activity where students submit a draft, get AI feedback, revise, and submit a final version. The teacher then sees the draft, the feedback, the final version, and an AI comparison of how the student used the feedback. See [[Home]] for an overview.

### Does the AI grade students?
**No.** The AI only gives feedback and a revision comparison. Teachers enter every grade.

### Does the AI rewrite the student's work?
**No.** It explains what to improve. Students make the changes themselves.

### Is this an AI-writing detector?
**No.** AI Proofreader doesn't try to detect whether a student used AI to write their work.

### How is it different from Moodle's Assignment activity?
It's built like an Assignment but adds a draft → AI feedback → final process, an AI revision comparison, Lexile-calibrated feedback, and optional research surveys. It doesn't support group submissions, multiple attempts, scale grading, or the "No submission" type.

### What grade levels does it support?
Grades **3–12**. It was designed and tested for grades 5–12.

### What subjects does it work for?
Any subject with written responses. It was developed for **ELA, Science, and Social Studies**.

### What does it cost?
The plugin is free and open source under the GNU GPL v3. You'll need an AI provider, either a paid hosted service or a model you host yourself.

### What languages does it support?
The interface is in **English**. Moodle language packs can translate it. The language of the AI feedback depends on your AI model and your default AI instructions.

---

## For Administrators

### Which Moodle versions are supported?
Moodle **4.5 and later**. It relies on the AI subsystem introduced in 4.5.

### Which AI providers work?
Any provider configured in Moodle's AI subsystem with the **Generate text** action, such as OpenAI, Azure OpenAI, Ollama, or other provider plugins. See [[Configuration]].

### Can student writing stay on our own network?
Yes. Use a locally hosted model (for example, through Ollama or vLLM) as your Moodle AI provider. See [[Privacy and Data Handling]].

### Why are there two plugins?
**AI Proofreader** is the activity. **AI Proofreader Report** holds the site-wide survey and data settings and the cross-course reports. Both are required and must be installed together. See [[Installation]].

### The installer says a dependency is missing.
Both plugin folders must be in place, with the exact names `mod/aiproofreader` and `local/aiproofreaderreport`, **before** you run the upgrade. GitHub ZIP downloads need to be renamed. See [[Installation#troubleshooting]].

### Feedback is slow when a whole class submits at once.
AI requests are processed in the background, so students aren't stuck on a loading page, but speed still depends on your AI provider. For local models, the server's GPU capacity and how many requests it handles at once make the biggest difference. Hosted providers may have rate limits.

### Why don't the reports show some students?
Reports include only students enrolled in the **report scope** courses set in AI Proofreader Report's settings. See [[Configuration#report-scope]].

### Do I have to turn on surveys?
No. Surveys are **off by default**, and the plugin works as a feedback-only tool without them.

### How do I record which AI model was used?
Fill in **Current AI model label** in AI Proofreader Report's settings, and update it whenever you change models. Moodle doesn't reliably report the model on its own.

### Images in the instructions aren't reaching the AI.
Image input requires a separate OpenAI-compatible **vision model endpoint**, turned on in AI Proofreader's settings. Also make sure the endpoint's host isn't on Moodle's cURL blocked hosts list. Only teacher-supplied images are sent, not images in student submissions.

---

## For Teachers

### Can I use a rubric?
There's no rubric builder. Put rubric points in the **Additional AI instructions** field, which only the AI sees. Students see only the assignment instructions.

### Can I convert an existing Assignment?
Yes. When adding a new AI Proofreader activity, use **Load from existing Assignment**. The original Assignment is hidden from students, not deleted. See [[Creating an AI Proofreader Activity#import-from-an-existing-assignment]].

### Can students submit more than once?
Each student has one draft and one final version per activity. If a final version needs more work, use **Return to draft** so the student can resubmit. See [[Teacher Grading Guide#returning-work-to-draft]].

### Can students see the AI's 1–5 "feedback followed" score?
**No.** Only teachers see it. Students see the AI's written notes on their revision.

### Can I use a grading scale instead of points?
No. AI Proofreader supports **points** or **None** (not graded).

### Do grades go to the gradebook?
Yes, for activities graded with points. Activities with grade type **None** don't send anything to the gradebook.

### A student turned in the same work for the draft and the final.
For typed text, the plugin checks for this before submission. For Word and Google Drive submissions, the grading page tells you whether the final version changed. Use **Return to draft** if needed.

### Students' Google Doc links don't work.
The Doc must be shared as **"Anyone with the link can view."** Or students can choose the Doc from their Drive with the file picker, if your site has it set up, which doesn't require changing the sharing. See [[Student Guide#tips-for-google-drive-links]].

---

## Feedback Quality

### The feedback is too hard for my students to read.
Check the activity's **Grade level**. Feedback is written to the Lexile one grade level **below** the one selected, so set it to your students' actual grade, not the difficulty of the topic.

### The feedback misses the point of the assignment.
Make the **assignment instructions** more specific, and use **Additional AI instructions** to list what a strong response should include. See [[Creating an AI Proofreader Activity#writing-instructions-that-get-good-feedback]].

### The feedback is too harsh, too long, or the wrong format everywhere.
That's controlled site-wide by the **Default AI instructions**. Ask your site administrator to adjust them.

### The AI comparison seems wrong.
AI can make mistakes. Use your own judgment, and note concerns in the teacher survey if surveys are on. Consistent problems may mean the AI model needs changing.

---

## Contributing

### How do I report a bug?
Open an [Issue](https://github.com/bapool/moodle-mod_aiproofreader/issues) with your Moodle version, plugin versions, AI provider, and any error messages. **Don't include student information.**

### Can I contribute code?
Yes. Fork the repository and open a pull request. Code must follow the [Moodle coding style](https://moodledev.io/general/development/policies/codingstyle) and pass `moodle-plugin-ci` checks.

### Can I suggest a feature or share how my school uses it?
Please do. Start a thread in [Discussions](https://github.com/bapool/moodle-mod_aiproofreader/discussions).

---

← [[Privacy and Data Handling]] · Back to [[Home]]