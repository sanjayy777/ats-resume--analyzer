# ATS Resume Analyzer

A browser-based tool that compares a resume with a job description and produces a transparent 0–100 match score, matched and missing skills, section checks, and targeted improvement suggestions.

**Live demo:** Add your Vercel URL here after deployment.

## Why I built this

Many job seekers apply with the same resume for every role and receive no feedback about missing skills or weak sections. I built this project to make that feedback immediate and understandable while keeping resume data private.

## Features

- Upload a PDF or plain-text resume, or paste resume text directly
- Paste any job description for comparison
- Extract PDF text locally in the browser with PDF.js
- Calculate a transparent 0–100 score from five categories:
  - Skill and keyword match — 40 points
  - Resume sections — 20 points
  - Contact details and profile links — 15 points
  - Quantified impact — 15 points
  - Readability and length — 10 points
- Show matched skills and prioritize missing skills
- Check for important resume sections and contact information
- Generate specific improvement suggestions
- Load a fictional sample resume and job description for an instant demo
- Copy or download the analysis report
- Responsive interface with light and dark themes

## Privacy

Resume analysis runs locally in the browser. The application does not send resume text to a backend server or store it in a database.

## Tech stack

- HTML5
- CSS3
- JavaScript
- PDF.js for client-side PDF text extraction
- Git and GitHub for version control
- Vercel for deployment

## How it works

1. The user uploads a resume or pastes its text.
2. PDF files are parsed in the browser and converted to text.
3. The resume and job description are normalized for comparison.
4. Relevant skills and keywords are detected in both documents.
5. The application checks resume structure, contact details, quantified achievements, and readability.
6. Category scores are combined into an overall estimate with explanations and suggestions.

## Run locally

Because PDF extraction uses browser APIs, run the project through a local web server instead of opening the file directly.

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Deploy on Vercel

1. Push this repository to GitHub.
2. Import the repository into Vercel.
3. Select **Other** as the framework preset.
4. Leave the root directory as `./`.
5. Leave the build command and output directory empty.
6. Deploy.

## Limitations

- This is a rule-based estimate, not a replica of any company's applicant tracking system.
- Keyword matching cannot fully understand context, experience quality, or project depth.
- Image-only or scanned PDFs may not contain extractable text; users can paste the resume text instead.
- A high score does not guarantee an interview, and missing keywords should only be added when they honestly reflect the candidate's skills.

## Future improvements

- Add more skill synonyms and role-specific keyword libraries
- Support DOCX resumes
- Add visual keyword highlighting in the resume text
- Save previous analyses locally
- Add automated tests for scoring and keyword detection
- Rebuild the interface with React and Vite

## Development note

I used AI-assisted development during implementation, then reviewed the logic, tested the application with sample and pasted resumes, and documented how the scoring and privacy model work.

## Author

**S. Sanjay** — Chennai, Tamil Nadu

- GitHub: https://github.com/sanjayy777
- LinkedIn: https://www.linkedin.com/in/sanjay4151
