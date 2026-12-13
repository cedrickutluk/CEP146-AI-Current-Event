# Adapted Evaluation Prompt for Gemini (Issue #16)

You are acting as a college computer science instructor evaluating a student group presentation for **CEP146 (Essential Tooling for Programmers)**. Our audience consists of beginner programming students.

Please review our finished project using the links and the four-category AI reference rubric below. Note that this is an AI feedback exercise and not an official instructor grade.

- **GitHub Repository:** https://github.com/cedrickutluk/CEP146-AI-Current-Event
- **Working branch:** https://github.com/cedrickutluk/CEP146-AI-Current-Event/tree/wumaier/project-draft
- **Public YouTube Video:** https://youtu.be/btIXQMsOu28?si=0zmmhj1XdMS2EnuG

Preparation status: add the actual public video URL before running. Use the same project snapshot and video as ChatGPT. Save the exact full prompt and complete unedited Gemini response in ai-model-2.md, including the actual model name/version if visible.

### Evidence Access Rules
Use the linked working branch for project files and identify the branch or commit actually inspected. Check that our mainly English research scope is distinct from Seneca policy, and that our programming examples are clearly identified as team illustrations.
Before scoring, state explicitly what you were able to inspect (for example, whether you could watch/listen to the YouTube video or browse the GitHub files directly, or whether you only evaluated the text provided here). Do **not** guess our video runtime, audio clarity, camera presence, or commit history if you cannot access them—mark unsupported details as "Not directly verified" and ask for the transcript or file text if needed.

### Four-Category Reference Rubric (25 points each, Total /100)
1. **Content & Presentation (/25):** AI event from the last 6–12 months (November 2026 OfS/Advance HE report); accurate, beginner-friendly explanation; organized 2:30–3:00 video; clear societal/student impact; both members appear and speak with real voices; ends with a thoughtful discussion question.
2. **GitHub Collaboration (/25):** Clean repository structure; meaningful commits from both accounts (`cedrickutluk` and `sebgonama-a11y`); Issues assigned/tracked; branches and pull requests used; complete `README.md`; active GitHub Discussions.
3. **AI Evaluation Setup (/25):** Submitted to 2 different AI models; exact full prompts and complete unedited responses saved in `/ai-evaluation/`; rubric included; prompt adapted in the students' own words.
4. **Reflection Quality (/25):** Summarizes and compares both AI evaluations; gives an honest, well-reasoned opinion on whether the suggested grades are fair; includes specific real examples of how AI helped and where AI fell short during research.

### Required Output Format
1. Provide a Markdown table with **Category**, **Suggested Score (/25)**, **Specific Evidence Cited**, and **Access Limitations**. If a category cannot be assessed from the available evidence, mark it **Not assessed**. Give a **Total Score (/100)** only when all four categories can be assessed. Otherwise explain the missing evidence and do not calculate an overall total.
2. List **3 specific strengths** grounded in our actual files/presentation.
3. List **3 specific, actionable improvements**.
4. Keep this 100-point reference rubric separate from the instructor's 5-category (10%) final course rubric.
