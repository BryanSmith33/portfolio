# imbryan.com

Personal site for Bryan Smith. One static page: plain HTML and CSS, no build step, no JavaScript.

## Files

- `src/index.html`: the page
- `src/styles.css`: styles
- `src/assets/bryan_smith_resume.pdf`: the resume linked from the page
- `vercel.json`: serves `src/` on Vercel with no build, and redirects `www.imbryan.com` to `imbryan.com`

## Preview locally

```sh
python3 -m http.server 8000 -d src
```

Then open http://localhost:8000.

## Deploy

Vercel deploys `main` to production and every pull request to a preview URL.
