# Project 01: Portfolio Site Connected to This Journal
<!-- summary: Portfolio website that builds its project list from this repository through the GitHub API, with DOMPurify sanitization and a strict Content Security Policy. -->

## Goal
Have my website ([neftaligarcialopez.live](https://neftaligarcialopez.live)) show my labs without me editing the site every time. When I add a writeup to this repo, it shows up on the site by itself.

## Setup
- Site code: [neffyG/Portfolio](https://github.com/neffyG/Portfolio), plain HTML, CSS, and JavaScript
- Hosting: GitHub Pages, with the domain through Cloudflare
- Content: this repo. Every `.md` file inside a folder (like `homelab/04-promote-domain-controller.md`) is a project. A folder's own `README.md` is skipped.

## How it works
1. When someone opens the site, it asks the GitHub API for the list of files in this repo.
2. It picks out the writeups and reads each one from `raw.githubusercontent.com`.
3. From each file it takes the title (first heading) and the first paragraph (the Goal), and the date the file was first added.
4. Each writeup becomes one layer of rock on the page. Newest is on top, so the deeper you scroll, the older the lab.
5. The folder decides the label and the drawing: `homelab/` shows up as "Home lab", `python/` as "Python", and so on.
6. Clicking a layer opens the full writeup right on the site, with my screenshots.

```
I push a writeup here  →  GitHub API  →  site builds a new layer
```

![Rock layers on the site](portfolio-layers.png)

## Problems and fixes
- **GitHub only allows 60 API calls an hour per visitor.** The site saves what it loaded in the browser for 10 minutes, and keeps a backup list (`projects.json`) in the site repo in case GitHub says no.
- **Markdown from GitHub is outside input.** It could have HTML in it, so it goes through DOMPurify before it touches the page.
- **The site only runs its own scripts.** A Content Security Policy allows scripts and styles from the site itself, and only lets it talk to GitHub.
- **GitHub Pages can't send security headers**, so I can't block other sites from loading mine in a frame that way. A small script breaks out of any frame instead.
- **Screenshots and links broke on the site.** Relative paths like `screenshots/05.png` pointed at my domain instead of GitHub. The site now rewrites them to point back to this repo.
- **Cloudflare kept serving the old version after updates.** Each script and stylesheet link has a `?v=` number, and I raise it on every change.

## Result
Five projects on the site so far, all pulled from this repo. Adding a lab is just: write it up, push it, and it's live.
