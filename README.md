# Morgan Motor Company — Client-Consultant Case Dashboard

A single-page case dashboard on Sir John Harvey-Jones's 1990 BBC *Troubleshooter*
visit to the Morgan Motor Company, prepared for Day 1, Sessions 3 & 4 —
*The Client-Consultant Relationship and Consulting Cycle*.

**Live page:** enable GitHub Pages (see below) and this will be served at
`https://<your-username>.github.io/<repo-name>/`

## Contents

Six segments, matching the exercise's discussion questions:

1. Case summary
2. Relationship defined between consultant and client
3. Diagnosis and implementation undertaken (includes a client-system diagram)
4. Successes and failures in implementation, and what accounts for them
5. Characterising the client-consultant relationship
6. Advice to enhance the client-consultant relationship

## Before presenting

The evidence slots (dashed brass boxes marked `00:00`) are placeholders —
fill them in with real timestamps from the episode as your group watches.
The case summary was compiled from public accounts of the episode rather
than the recording itself; verify the order-book and output figures against
the video before class.

## Publishing with GitHub Pages

1. Push this repo to GitHub (see commands below).
2. On GitHub: **Settings → Pages → Build and deployment → Source → Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)` → **Save**.
4. Wait a minute, then visit `https://<your-username>.github.io/<repo-name>/`.

```bash
git init
git add .
git commit -m "Add Morgan Motor Company case dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

The dashboard is a single self-contained `index.html` (fonts loaded from
Google Fonts CDN, no build step, no dependencies) — no other setup is needed.
