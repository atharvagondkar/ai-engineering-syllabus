# AI Engineering Syllabus

AI engineering syllabus: LLMs, RAG, agents, evals, inference, MLOps, cloud deployment and forward-deployed engineering — topic-by-topic lessons.

Live site (once GitHub Pages is enabled): https://atharvagondkar.github.io/ai-engineering-syllabus/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

`.github/workflows/pages.yml` builds and deploys on push to `main`.
One-time setup: **Settings → Pages → Source: GitHub Actions**, then re-run the workflow.
