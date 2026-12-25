# Project notes and interview preparation

## 60-second explanation

I built an ATS Resume Analyzer to help job seekers understand how well a resume matches a specific job description. The user uploads a PDF or text resume, or pastes the resume text, then adds the job description. PDF.js extracts the text locally in the browser, so the resume is not sent to a server. The application compares skills and keywords, checks important sections and contact links, looks for quantified achievements, and evaluates readability. It combines those checks into a transparent 0–100 score and shows matched skills, missing skills, and specific improvements. It is a rule-based estimate rather than a real company ATS, which I clearly communicate to users.

## Questions to prepare

### Why did you build it?

Job seekers often receive no feedback after applying. I wanted to create a tool that gives immediate, understandable feedback before applying.

### How does PDF upload work?

The browser reads the selected file and PDF.js extracts text page by page. If the PDF is scanned or image-only and has no text layer, the application asks the user to paste the resume text instead.

### How is the score calculated?

The score has five weighted categories: skill and keyword match, resume sections, contact details and links, quantified impact, and readability or length. The breakdown is shown so the score is explainable rather than a black box.

### How do you identify missing skills?

The application detects relevant skills and keywords in the job description, checks whether they appear in the resume, and prioritizes missing items based on their emphasis in the posting.

### Why run everything in the browser?

Resumes contain personal information. Client-side processing avoids uploading or storing that information on a server and makes the static application simple to deploy.

### What are the limitations?

Keyword matching does not understand the full context or quality of experience. Different companies use different ATS products and screening rules, so the score is only an estimate. Users should never add skills they do not actually have.

### What would you improve next?

I would add DOCX support, a larger skill-synonym library, automated tests, saved analysis history, and a React/Vite version with reusable components.

## Honest answer about AI assistance

I used AI as a pair-programming tool during implementation. I reviewed the logic, tested the sample and pasted-text flows, documented the scoring and privacy model, and prepared the project for GitHub and Vercel. I can explain the PDF parsing, keyword matching, scoring categories, and limitations.

Only use the final sentence after studying the code and testing the deployed application yourself.

## Personal improvements to make before interviews

- Change at least one scoring weight and explain why.
- Add five skill synonyms, such as `JS` for JavaScript or `ReactJS` for React.
- Test three resumes against three different job descriptions.
- Record any incorrect missing-skill results and fix one.
- Add a screenshot to the README.
- Make each improvement as a separate Git commit with a clear message.
