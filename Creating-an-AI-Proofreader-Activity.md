# Creating an AI Proofreader Activity

This page walks teachers through adding an AI Proofreader activity to a course and explains each setting.

> **Already have the assignment as a regular Moodle Assignment?** Skip ahead to [Import from an existing Assignment](#import-from-an-existing-assignment). It copies most of the settings for you.

---

## Add the Activity

1. Open your course and turn **Edit mode** on.
2. In the section where you want the activity, click **Add an activity or resource**.
3. Choose **AI Proofreader**.

AI Proofreader uses the same icon as Moodle's Assignment activity, so it looks familiar in the course page.

---

## Import from an Existing Assignment

When adding a **new** AI Proofreader activity, you can copy settings from an Assignment in the same course.

1. At the top of the form, find the **Load from existing Assignment** dropdown.
2. By default, the list only shows Assignments **in the section you're adding to**. To see every Assignment in the course, uncheck **Only show assignments in this section**, then click **Load** once to refresh the list (even with nothing selected yet).
3. Choose the Assignment and click **Load**.

The form is filled in with the Assignment's:

- Name and description
- Dates
- Grade (including grade type **None**), grade category, and grade to pass
- Completion conditions
- Restrict access conditions
- Attached files (copied into **Additional files**)

**Review the form** and change anything you need, especially the AI settings, which don't exist in a regular Assignment. When you save:

- The new AI Proofreader activity is placed **directly after** the original Assignment.
- The original Assignment is **hidden from students**. It is not deleted.

> **Note:** If the original Assignment used a grading **scale** instead of points, the maximum grade isn't copied. AI Proofreader only supports point grading, so set the maximum points yourself.

---

## General

| Setting | What it does |
|---|---|
| **Assignment name** | The name students see on the course page. |
| **Assignment instructions** | What students see, **and** the main instructions sent to the AI. Write these as you normally would for students. The AI uses them to judge whether the writing meets the assignment. |
| **Additional files** | Optional files for students, such as a lab sheet, article, or graphic organizer. They appear with the instructions. If your site has image input turned on, images here are also sent to the AI. |

---

## AI Feedback

| Setting | What it does |
|---|---|
| **Grade level** | A combined grade and target Lexile, for example *Grade 9 (Lexile 1050L)*. The AI keeps its feedback at or below this reading level so students can understand it. For new activities, this usually defaults to the lowest grade of the students in your course. |
| **Minimum length** | **3 sentences** (default) or **2–10 paragraphs**. See [Minimum length rules](#minimum-length-rules) below. |
| **Additional AI instructions** | **Never shown to students.** Extra guidance only the AI sees. Use it for rubric key points, required vocabulary, concepts a strong answer should cover, or things to ignore. |

### Minimum length rules

- **Typed text:** Drafts and final versions below the minimum **can't be submitted**. The student sees an error and can keep writing.
- **Word uploads and Google Drive:** The submission is accepted, but the student's AI feedback says the draft is too short, and the grading page flags a final version that's too short.
- A **paragraph** counts only if it has at least two sentences, so MLA heading lines and titles aren't counted.
- Counting stops at a **Works Cited**, **Bibliography**, or **References** heading.

---

## Submission Types

Choose at least one. Students can pick a different type for their draft and their final version.

| Type | Notes |
|---|---|
| **Online text** | Students type or paste into a text editor. Formatting is kept for the teacher's view. |
| **File submission** | Word documents only. |
| **Google Drive** | Students either **paste a link** (the Doc must be shared as *Anyone with the link can view*) or **pick a Doc** from their Drive with the file picker, if your site has it set up. |

> **Tip:** For assignments with specific formatting requirements such as MLA, Word or Google Drive submissions keep the student's formatting. The grading page shows that formatting for typed text, Word documents, and Google Docs.

---

## Availability

| Setting | What it does |
|---|---|
| **Allow submissions from** | Students can't submit before this date. |
| **Due date** | Shown to students. Late submissions are still allowed until the cut-off date. |
| **Cut-off date** | No submissions accepted after this date. |

---

## Grade

| Setting | What it does |
|---|---|
| **Grade type** | **Point**: a grade out of Maximum points, sent to the gradebook. **None**: not graded. You still review the final version, add comments, and complete the teacher survey (if surveys are on), and students see "Teacher review" instead of a grade. |
| **Maximum points** | The highest grade possible (Point grading only). |
| **Grade category** | Where the grade goes in the gradebook. |
| **Grade to pass** | The minimum grade for completion and reporting. |
| **Hide grader identity from students** | Stored for future use. Grader identity isn't currently shown to students anywhere. |

The AI never grades. It gives feedback and a revision comparison. **You** enter the grade.

---

## Completion Conditions

Available when completion tracking is turned on for the course.

| Condition | Meaning |
|---|---|
| **View the activity** | The student opens the activity. |
| **Student must make a final submission** | The student finishes the full draft-and-final process. |
| **Receive a grade** | You've graded the final version. |
| **Receive a passing grade** | The grade meets *Grade to pass*. |

---

## Other Standard Settings

**Restrict access**, **Common module settings** (visibility, ID number, group mode), **Tags**, and **Competencies** work exactly as they do for any Moodle activity.

---

## Writing Instructions That Get Good Feedback

The AI's feedback is only as specific as the instructions it receives.

- **State the task clearly.** "Write a five-paragraph argumentative essay on…" works better than "Write about…"
- **List what a strong response includes.** Required elements, evidence, vocabulary, or structure.
- **Use Additional AI instructions for what students shouldn't see**, such as rubric criteria, common mistakes to watch for, or "don't comment on citation format for this assignment."
- **Match the grade level to your students**, not to the difficulty of the topic. It controls how the feedback is written.
- **Keep it focused.** Very long instructions can make feedback less specific.

### Example

**Assignment instructions (students see this):**
> Write a one-paragraph claim-evidence-reasoning (CER) response explaining whether the data from our plant growth lab supports the hypothesis that more light increases growth. Use at least two specific measurements from your data table.

**Additional AI instructions (AI only):**
> A strong response states a clear claim, cites at least two numerical measurements, and explains *why* light affects photosynthesis. Students often confuse correlation with causation, so point that out if you see it. Don't comment on lab report formatting.

---

## After You Save

- Use **Preview** or log in as a test student to try the draft-and-final process before students do.
- See the [[Student Guide]] for what students see, and the [[Teacher Grading Guide]] for reviewing and grading.

---

← [[Configuration]] · Back to [[Home]] · Next: [[Student Guide]] →