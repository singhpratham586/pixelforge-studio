# ✦ PixelForge Studio

> A pixel-art creative desktop for turning small ideas into live web projects.

[![Live demo](https://img.shields.io/badge/Live%20Demo-Open%20PixelForge-b9ff9b?style=for-the-badge&labelColor=171020)](https://pixelforge-studio-ruddy.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-ef9fd2?style=for-the-badge&labelColor=171020)](LICENSE)
[![Built with HTML, CSS and JavaScript](https://img.shields.io/badge/HTML%20%2B%20CSS%20%2B%20JavaScript-a98bbb?style=for-the-badge&labelColor=171020)](#technology)

![PixelForge Studio](https://img.shields.io/badge/MAKE%20WEB%20MAGIC.-171020?style=for-the-badge&labelColor=b9ff9b)

**[Open the live studio →](https://pixelforge-studio-ruddy.vercel.app/)**

## What is PixelForge?

PixelForge Studio is a cozy, retro-inspired browser workspace for building front-end projects. It combines a live code playground, Markdown editor, project library, cloud saving, templates, exports, focus tools, and a cursor-following pixel cat in one place.

## Features

### ✦ Create in a live playground

- Edit multi-file HTML, CSS, JavaScript, JSON, and text projects
- See changes in a responsive live preview
- Switch the preview between desktop, tablet, and mobile sizes
- Use the built-in editor or Monaco Editor when available
- Add, rename, and remove project files

### ☁ Keep projects safe

- Required email verification before entering the studio
- Passwordless magic-link sign-in powered by Supabase Auth
- Private cloud projects with **Cloud Save** and **Cloud Open**
- Browser-based local autosave and project library

### ✎ Tell the project story

- Markdown README editor with instant rendered preview
- Formatting shortcuts and table-of-contents helper
- Ready-to-use README, portfolio, landing page, and dashboard templates
- Download Markdown or a standalone HTML page

### ↓ Take the work anywhere

- Export projects as standard ZIP files
- Import compatible web-project ZIP files
- Download standalone HTML and README files

### ☾ Focus with intention

- 25-minute focus ritual timer
- Optional generative ambience with rain, room tone, and soft keyboard ticks
- Pixel-art interface with a cursor-reactive cat

## Technology

| Area | Tools |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Editor | Monaco Editor, with an offline textarea fallback |
| Authentication | Supabase passwordless magic links |
| Database | Supabase Postgres with Row Level Security |
| Hosting | Vercel |

## Run locally

This is a static project, so no build step is required.

```bash
git clone https://github.com/singhpratham586/pixelforge-studio.git
cd pixelforge-studio
```

Open `dist/index.html` in a modern browser, or use a lightweight local server:

```bash
npx serve dist
```

> To use cloud saving on your own deployment, configure your own Supabase project URL, publishable key, authentication redirect URL, and `projects` table policies.

## Project structure

```text
pixelforge-studio/
├── dist/
│   ├── index.html     # Interface and studio layout
│   ├── styles.css     # Pixel-art design system and responsive styles
│   └── app.js         # Playground, previews, exports, auth, and cloud saving
├── LICENSE
└── README.md
```

## Privacy and security

- The studio requires verified email sign-in before its workspace can be opened.
- Cloud projects are associated with their owner in Supabase.
- Row Level Security restricts access to a user’s own projects.
- Only the Supabase publishable key is used in the browser; no server secret is exposed.

## Roadmap

- [x] Interactive pixel-art landing page
- [x] Live HTML, CSS, and JavaScript workspace
- [x] Markdown and README studio
- [x] Local and cloud project saving
- [x] Passwordless authentication
- [ ] Shareable public project links
- [ ] Version history and restore points
- [ ] Real-time collaboration

## License

This project is available under the [MIT License](LICENSE).

---

Made with focus, curiosity, and a little magic by **Pratham Singh Bisht** ✦
