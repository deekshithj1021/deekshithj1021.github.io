# deekshithj1021.github.io

Personal website of Deekshith Jagadeesh. One HTML file with no build step and no server, so it runs on GitHub Pages as it is.

## What's on it

- **Ask my CV**: visitors type a question and get an answer with numbered sources. A small BM25 search engine runs in the visitor's browser over the passages in `KB` inside `index.html`. Nothing is sent to a server and there is no API key.
- **English / German switch**: the first visit picks the visitor's browser language, and the choice is remembered.
- **How BearingBot works**: a clickable six-stage walkthrough of the production RAG pipeline.
- **Projects as a parts list**: each row opens a full case study (problem, approach, result, my part, plus a flow diagram).

## Files

- `index.html`: the whole site
- `photo.jpg`: profile photo
- `Deekshith_Jagadeesh_CV.pdf`: the public web version of the CV (no phone number or street address)

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository named exactly `deekshithj1021.github.io`.
2. Upload all four files to the `main` branch.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute or two the site is live at https://deekshithj1021.github.io

From the terminal:

```bash
git init
git add .
git commit -m "Personal website"
git branch -M main
git remote add origin https://github.com/deekshithj1021/deekshithj1021.github.io.git
git push -u origin main
```

## Editing

All content is in the `<script>` block near the end of `index.html`, in English and German:

- `AVAILABLE`: your start date (used in the title block and in the assistant's answers)
- `WORK`, `STEPS`, `THESIS`, `PROJECTS`, `EDU`, `SKILLS`: the page sections
- `KB`: what the assistant knows. Each passage has English and German text, keywords, and a `ref` that its citation jumps to. When you add a project, add a passage for it here too.


