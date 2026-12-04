# Omar Ibrahim — Security Portfolio

**Live site: [0xomar-ibrahim.github.io/Portfolio](https://0xomar-ibrahim.github.io/Portfolio/)**

The source of my personal portfolio as a junior penetration tester: profile, findings, projects, lab write-ups,
skills and credentials. It is a static site with no build framework, deployed to GitHub Pages.

## What's on it

- **Findings**: a responsibly disclosed IDOR that exposed personal data on a production website.
- **Projects**: security-focused case studies, each with the threat model and how it was tested.
- **Write-ups**: TryHackMe and Hack The Box walkthroughs, each on its own reader page.
- **Arsenal, training and credentials**: tools, courses and certificates.

## How it's built

| Concern | Choice |
|---|---|
| Pages | Hand-written HTML, CSS and vanilla ES modules |
| Motion | GSAP + ScrollTrigger + SplitText, Lenis smooth scrolling, Motion |
| Hero | A procedural circuit-board scene in Three.js |
| Write-ups | Markdown rendered with marked, sanitized with DOMPurify, highlighted with highlight.js |
| Hosting | GitHub Pages, deployed by GitHub Actions on every push |

### Security choices

- **Strict Content-Security-Policy**: `script-src 'self'`, `object-src 'none'`, `base-uri 'self'`, `form-action 'none'`.
  No inline scripts and no third-party script hosts.
- **Self-hosted libraries**: every script lives in `assets/vendor/`, so nothing executable is loaded from a CDN.
- **Sanitized Markdown**: write-up HTML passes through DOMPurify before it reaches the page.
- **No secrets in write-ups**: flags, passwords and cracked hashes are never published.

## Repository layout

```
index.html            main page
writeups.html         write-up list
writeup.html          write-up reader  (writeup.html?p=<slug>)
style.css             all styles
js/                   page modules (hero, work, console, write-ups…)
projects-data.js      project case studies
certificates-data.js  certificates
assets/vendor/        self-hosted third-party libraries
writeups/             one Markdown file per write-up (+ images/)
scripts/              build-writeups.mjs: builds writeups/index.json
.github/workflows/    GitHub Pages deployment
```

## Run it locally

```bash
node scripts/build-writeups.mjs    # build the write-up index
python -m http.server 8000         # serve the folder
```

Then open <http://localhost:8000>.

## Adding a write-up

1. Add a Markdown file to `writeups/` with a front-matter block (`title`, `date`, `type`, `summary`, `tags`).
2. Push. The deploy workflow rebuilds `writeups/index.json` and publishes the site.

See [`writeups/README.md`](writeups/README.md) for the full format.

## Contact

[LinkedIn](https://linkedin.com/in/0x4fmar) · [GitHub](https://github.com/0xOmar-Ibrahim) · omarforsec@gmail.com
