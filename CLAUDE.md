# PMP Command Deck

A single-page PMP exam study dashboard, served by GitHub Pages from `index.html` on `main`.
Live site: https://chelseamerrill.github.io/pmp-study/

## How it's built
- Everything lives in `index.html`: markup, CSS (in `<style>`), and JS (in `<script>`). No build step.
- Tabs: Glossary, Content, Quizzes & Reports, Study Timeline, Study Guide.
- Study sources are embedded as base64-encoded markdown strings (`*_B64` vars) and rendered with marked.js from cdnjs.
- The quiz question bank is a JS array of objects (`id`, `area`, `ch` choices, `c` correct index, `domain`, `topic`, `a` explanation).
- Running notes are the `NOTES_MD` string.
- Domain weights follow the July 2026 PMP Exam Content Outline: People 33%, Process 41%, Business Environment 26%.

## Working on it
- Edit `index.html` directly; open it in a browser to check.
- Keep it a single self-contained file so Pages serves it as-is.
- When adding a source, base64-encode the markdown (UTF-8) and add it alongside the existing `*_B64` vars.
- Update the `snapshot-date` in the sidebar when content is refreshed.
- Pushing to `main` redeploys the site.
