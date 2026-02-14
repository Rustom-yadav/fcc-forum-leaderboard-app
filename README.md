# fCC Forum Leaderboard

**Live:** [View Demo](https://rustom-yadav.github.io/fcc-forum-leaderboard-app/)  
**Repo:** [Source Code](https://github.com/Rustom-Yadav/fcc-forum-leaderboard-app)

---

## About

A single-page app that shows the **latest topics** from the freeCodeCamp forum in a table. On load, it fetches data from fCC’s `latest.json` API and renders each topic with: title (linked to the forum thread), category badge (Career, JavaScript, Python, HTML-CSS, Support, etc.), avatars of users who replied, reply count, view count (e.g. 1k), and last activity (e.g. 2h ago, 3d ago). Clicking a title or category takes you to the forum.

## How it works

- **Fetch** — `script.js` requests `forum-latest/latest.json` from the fCC CDN.
- **Process** — Each topic gets a category name and CSS class from its category id, poster user ids are matched to users for avatars, views are formatted (e.g. 1k for 1000+), and timestamps are turned into relative time (e.g. 5m ago).
- **Display** — Rows are built and inserted into the `posts-container` tbody: topic link, category link, avatar images, reply count, view count, and activity time.

## Project structure

```
fcc-forum-leaderboard-app/
├── index.html
├── style.css
├── script.js
├── README.md
├── LICENSE
└── .gitignore
```
