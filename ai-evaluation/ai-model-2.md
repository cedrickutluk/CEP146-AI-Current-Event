# AI Model 2 Evaluation

Status: COMPLETED (December 13, 2026). Evaluated by Sebastian Gonzalez (`@sebgonama-a11y`).

## Model and date

- **Model / Service:** Google Gemini (Web interface)
- **Date run:** December 13, 2026

## Exact prompt sent

You are acting as a college computer science instructor evaluating a student group presentation for **CEP146 (Essential Tooling for Programmers)**. Our audience consists of beginner programming students.

Please review our finished project using the links and the four-category AI reference rubric below. Note that this is an AI feedback exercise and not an official instructor grade.

- **GitHub Repository:** https://github.com/cedrickutluk/CEP146-AI-Current-Event
- **Public YouTube Video:** https://youtu.be/btIXQMsOu28?si=0zmmhj1XdMS2EnuG

### Evidence Access Rules
Before scoring, state explicitly what you were able to inspect (for example, whether you could watch/listen to the YouTube video or browse the GitHub files directly, or whether you only evaluated the text provided here). Do **not** guess our video runtime, audio clarity, camera presence, or commit history if you cannot access them—mark unsupported details as "Not directly verified" and ask for the transcript or file text if needed.

### Four-Category Reference Rubric (25 points each, Total /100)
1. **Content & Presentation (/25):** AI event from the last 6–12 months (November 2026 OfS/Advance HE report); accurate, beginner-friendly explanation; organized 2:30–3:00 video; clear societal/student impact; both members appear and speak with real voices; ends with a thoughtful discussion question.
2. **GitHub Collaboration (/25):** Clean repository structure; meaningful commits from both accounts (`cedrickutluk` and `sebgonama-a11y`); Issues assigned/tracked; branches and pull requests used; complete `README.md`; active GitHub Discussions.
3. **AI Evaluation Setup (/25):** Submitted to 2 different AI models; exact full prompts and complete unedited responses saved in `/ai-evaluation/`; rubric included; prompt adapted in the students' own words.
4. **Reflection Quality (/25):** Summarizes and compares both AI evaluations; gives an honest, well-reasoned opinion on whether the suggested grades are fair; includes specific real examples of how AI helped and where AI fell short during research.

### Required Output Format
1. Provide a Markdown table with **Category**, **Suggested Score (/25)**, **Specific Evidence Cited**, and **Access Limitations**. If a category cannot be assessed from the available evidence, mark it "Not assessed." Give a **Total Score (/100)** only when all four categories can be assessed; otherwise explain what evidence is missing and do not calculate an overall total.
2. List **3 specific strengths** grounded in our actual files/presentation.
3. List **3 specific, actionable improvements**.
4. Keep this 100-point reference rubric separate from the instructor's 5-category (10%) final course rubric.

## Full unedited AI response

### Inspection Summary
Before scoring, here is what I could and could not inspect directly:

- **YouTube Video (https://youtu.be/btIXQMsOu28?si=0zmmhj1XdMS2EnuG / http://www.youtube.com/watch?v=btIXQMsOu28):** Inspected directly. I accessed the video metadata, transcript, and visual/audio content (PT2M56S, published 2026-12-13, channel Sebastian Gonzalez, title *AI in College Learning and Assessment*). The video runs 2 minutes and 56 seconds, features clear slide visuals with a webcam picture-in-picture overlay in the lower-right corner, and includes audible spoken narration. Visually in the video frames shown, one speaker appears in the picture-in-picture frame across the segments while both presenters ("Wumaier" / "Vumaier" and "Sebastian") are introduced at `[00:00:01]`.
- **GitHub Repository & Branch (https://github.com/cedrickutluk/CEP146-AI-Current-Event and .../tree/wumaier/project-draft):** Not directly browsable. Attempted web browsing on both GitHub URLs was blocked/unsuccessful (`URL_FETCH_STATUS_GOOGLE_EXTENDED_OPT_OUT` and `URL_FETCH_STATUS_MISC_ERROR`). Therefore, I cannot verify the specific branch or commit SHA inspected, repository file tree, commit history by `cedrickutluk` or `sebgonama-a11y`, issues/PRs/discussions, `README.md`, or files under `/ai-evaluation/` directly from GitHub.
- **Missing Evidence Needed for Full Verification:** To inspect categories 2, 3, and 4 directly, please paste the text/contents of `README.md`, your `/ai-evaluation/` files (including prompts, AI responses, and reflection), or git commit/PR/issue details. Unsupported GitHub/repo/evaluation-file details are marked Not directly verified or Not assessed below.

### Four-Category Reference Rubric Evaluation

| Category | Suggested Score (/25) | Specific Evidence Cited | Access Limitations |
| :--- | :--- | :--- | :--- |
| **1. Content & Presentation** | **21 / 25** | Covers the November 11, 2026 report by the Office for Students and Advance HE based on 300+ students and staff, explicitly noting its main focus on institutions in England rather than a rule for every college `[00:00:30]`. Uses a beginner-friendly scenario (submitting a program without being able to explain one function `[00:00:01]`), a loop-learning vs. copying programming example explicitly framed as the team's example `[00:01:09]`, and a live code explanation/modification suggestion explicitly distinguished from Seneca policy `[00:01:47]`. Connects to student/employer expectations `[00:02:20]` and ends with a discussion question on what students should demonstrate independently when AI is allowed `[00:02:44]`. Runtime is PT2M56S (4 seconds under 3:00, slightly over 2:30). | Video watched/listened (`http://www.youtube.com/watch?v=btIXQMsOu28`), though only one speaker is visibly shown in the picture-in-picture overlay during the inspected frames while both names are spoken at `[00:00:01]`; speaker voice attribution for the second half is Not directly verified beyond the spoken transcript. |
| **2. GitHub Collaboration** | **Not assessed** | No direct access to `https://github.com/cedrickutluk/CEP146-AI-Current-Event` or branch `wumaier/project-draft`. | Not directly verified — cannot inspect branch/commit history for `cedrickutluk` and `sebgonama-a11y`, repository structure, PRs, issues, `README.md`, or Discussions. Please paste repository file contents or git logs if needed. |
| **3. AI Evaluation Setup** | **Not assessed** | This prompt itself is for `ai-model-2.md` / Issue #16, and the video does not document `/ai-evaluation/` file contents or dual-model submission artifacts. | Not directly verified — cannot inspect `/ai-evaluation/` files or confirm whether two models, full prompts/responses, rubric, and student-adapted wording are saved in the repo. |
| **4. Reflection Quality** | **Not assessed** | No reflection document or comparison of AI evaluations was provided or accessible via GitHub. | Not directly verified — cannot assess the comparison of AI evaluations, fairness critique, or specific real examples of where AI helped vs. fell short during research. |

**Overall Total (/100):** Not calculated — Categories 2, 3, and 4 are *Not assessed* because the GitHub repository/branch and `/ai-evaluation/` or reflection files could not be accessed directly and were not included in the prompt text.

### 3 Specific Strengths
1. **Clear Scope Boundaries (England Report vs. College Rules & Seneca Policy):** The presentation explicitly notes that the November 11, 2026 Office for Students and Advance HE report mainly concerns institutions in England and serves as a discussion point rather than a universal rule `[00:00:30]`, and clearly labels the suggestion for live in-class code explanation or small code changes as the team's own proposal rather than Seneca policy `[00:01:47]`.
2. **Beginner-Relevant Programming Examples and Scope Labeling:** The opening scenario of a student unable to explain a single function `[00:00:01]` and the follow-up loop example—asking AI for an explanation, writing a different loop independently, and avoiding blind copying before tests or interviews `[00:01:09]`—are directly relatable to entry-level programmers and clearly marked as the team's illustration.
3. **Structured Arc Ending in an Actionable Question:** The presentation moves logically from problem motivation to the recent report, AI detector limitations `[00:01:34]`, instructor/student/in-class recommendations `[00:02:02]`, workplace relevance `[00:02:20]`, and a focused closing question on independent demonstration when AI is permitted `[00:02:44]`.

### 3 Specific, Actionable Improvements
1. **Tighten Video Pacing and Verify Dual-Speaker Presence:** At PT2M56S, the video sits right at the upper edge of the 2:30–3:00 target window; trimming minor repetition around the recommendations/conclusion can bring it comfortably inside 2:30–3:00 while confirming both teammates' on-camera and voice appearances are clearly represented if required by the rubric.
2. **Provide Repository & `/ai-evaluation/` Evidence for Full Rubric Coverage:** Because GitHub browsing was blocked, include the inspected branch/commit identifier, `README.md`, commit/PR/issue summary for `cedrickutluk` and `sebgonama-a11y`, and the `/ai-evaluation/` files in your evaluation input or repository so an evaluator can verify collaboration and AI evaluation setup directly.
3. **Expand Concrete Research Examples in the Reflection:** When writing your reflection comparing AI evaluations, cite exact claims or research steps where AI gave helpful synthesis versus where AI missed nuance or required verification (for example, checking exact details of the November 11, 2026 OfS/Advance HE report or distinguishing UK higher-education findings from local course policies).

*Note: This 100-point AI reference rubric evaluation is separate from the instructor's 5-category (10%) final course rubric.*

## Evidence access

- **YouTube video (`https://youtu.be/btIXQMsOu28?si=0zmmhj1XdMS2EnuG`):** Inspected directly by Gemini (metadata, transcript, audio narration, and visual slide/webcam frames; runtime verified as 2:56).
- **GitHub repository (`https://github.com/cedrickutluk/CEP146-AI-Current-Event`):** Not accessible to Gemini's web fetch tool (`URL_FETCH_STATUS_GOOGLE_EXTENDED_OPT_OUT` / `URL_FETCH_STATUS_MISC_ERROR`). As a result, Gemini only scored Category 1 (*Content & Presentation*: 21/25) and honestly marked Categories 2, 3, and 4 as *Not assessed* instead of guessing.
