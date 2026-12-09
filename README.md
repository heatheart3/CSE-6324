# Failure Attribution in LLM Multi-Agent Systems: resource website

Static site (plain HTML/CSS with a little JS for the paper filter). No build step is needed.

- `index.html`: all content (overview, framework, papers, comparison, evaluation, resources, open problems, AI disclosure)
- `css/style.css`: styles

## Preview locally
    python3 -m http.server 8000   # then open http://localhost:8000

## Publish on GitHub Pages
1. Create a public repository and push the contents of this folder (index.html at the repo root).
2. On GitHub, go to Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at https://<username>.github.io/<repo>/ after a minute.
