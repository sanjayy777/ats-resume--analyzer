# GitHub and Vercel deployment checklist

## 1. Create the GitHub repository

Create a public repository named:

```text
ats-resume-analyzer
```

Suggested description:

```text
Browser-based resume analyzer that compares a resume with a job description and explains the match score, missing skills, and improvement areas.
```

Do not initialize it with a README, `.gitignore`, or license if you plan to push this folder, because those files are already included.

## 2. Push from a computer

Unzip the project, open a terminal inside the folder, and run:

```bash
git init
git add .
git commit -m "Build ATS resume analyzer"
git branch -M main
git remote add origin https://github.com/sanjayy777/ats-resume-analyzer.git
git push -u origin main
```

## 3. Deploy with Vercel

1. Sign in to Vercel with GitHub.
2. Choose **Add New → Project**.
3. Import `ats-resume-analyzer`.
4. Framework preset: **Other**.
5. Root directory: `./`.
6. Build command: leave empty.
7. Output directory: leave empty.
8. Click **Deploy**.

## 4. Finish the project presentation

- Replace the live-demo placeholder in `README.md` with the Vercel URL.
- Add the Vercel URL to the GitHub repository's **About → Website** field.
- Add topics such as `javascript`, `resume-analyzer`, `pdf-js`, `ats`, and `vercel`.
- Test the deployed site in Chrome, including PDF upload and the sample demo.
- Add the live link and GitHub repository link to the resume only after testing.
