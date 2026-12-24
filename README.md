# iamsrkg.github.io

The root of my GitHub Pages site. Anyone who opens **https://iamsrkg.github.io** is sent straight on to my portfolio at **https://iamsrkg.github.io/portfolio/** (source: [iamsrkg/portfolio](https://github.com/iamsrkg/portfolio)).

The portfolio lives in its own repository so it can be versioned and linked on its own. This repository only keeps the short root address working and gives every page on the domain an icon.

## What is in here

| File | What it does |
|---|---|
| `index.html` | Redirects `/` to `/portfolio/`. It uses `location.replace` (so the redirect does not add a step to the browser history) and keeps the query string and the `#hash`, with a `meta refresh` and a plain link as fallbacks when JavaScript is off. It carries the same title, description, canonical URL and Open Graph / Twitter card tags as the portfolio, so a link to `iamsrkg.github.io` shared in chat or on social media shows the portfolio preview. |
| `404.html` | The page GitHub Pages serves for an unknown path. It sends the visitor to `/portfolio/` and keeps the `#hash`. |
| `favicon.ico` | Browsers ask for `/favicon.ico` at the root of the domain, so this one file gives an icon to every page under `iamsrkg.github.io`, including the project sites. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without a Jekyll build. |

## How it is served

GitHub Pages builds the site from the root of the `main` branch. There is no build step and no framework: the files are served as they are committed.

## Pages on this domain

| Page | Source |
|---|---|
| [iamsrkg.github.io/portfolio](https://iamsrkg.github.io/portfolio/): portfolio, case studies, a live API to try, engineering notes | [portfolio](https://github.com/iamsrkg/portfolio) |
| [iamsrkg.github.io/opsflow-ai](https://iamsrkg.github.io/opsflow-ai/): OpsFlow AI dashboard preview with sample data | [opsflow-ai](https://github.com/iamsrkg/opsflow-ai) |
| [iamsrkg.github.io/tic-tac-toe](https://iamsrkg.github.io/tic-tac-toe/): real-time multiplayer Tic-Tac-Toe | [tic-tac-toe](https://github.com/iamsrkg/tic-tac-toe) |
| [iamsrkg.github.io/Video-Based-Dynamic-Human-Authentication-System](https://iamsrkg.github.io/Video-Based-Dynamic-Human-Authentication-System/): face recognition gate logger in the browser | [Video-Based-Dynamic-Human-Authentication-System](https://github.com/iamsrkg/Video-Based-Dynamic-Human-Authentication-System) |

## Run it locally

```bash
npx serve .
```

Opening the local server redirects to `/portfolio/`, which is not part of this repository; to work on the portfolio itself, clone [iamsrkg/portfolio](https://github.com/iamsrkg/portfolio).

## Author

Sudheer Kumar Gupta, backend engineer in Bangkok.
[Portfolio](https://iamsrkg.github.io/portfolio/) · [GitHub](https://github.com/iamsrkg) · [LinkedIn](https://www.linkedin.com/in/iamsrkg)
