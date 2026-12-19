<p align="center"><img src="assets/icon.png" width="96" alt="Zidha Studio icon"></p>

<h1 align="center">Zidha Studio Portfolio</h1>
<p align="center"><b>An architecture studio portfolio with an interactive 3D room.</b><br>
React, three.js (React Three Fiber) and GSAP.</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#credits">Credits</a>
</p>

<p align="center"><img src="assets/promo/promo.gif" width="720" alt="Zidha Studio portfolio promo"></p>

> This is the public showcase for the project. The source code is in a private repository.

## About

A portfolio website for Zidha Studio, an architecture and visualization studio in Jakarta. Visitors scroll through a landing page with the studio's featured work, then step into an isometric 3D home office. Objects in the room open the studio's pages: portfolio, design work, visualization work, resume, insight and contact.

The 3D room and its scene come from an open-source portfolio template (see [Credits](#credits)). This project builds the studio's site on top of it.

## Features

- **Scrolling landing page**: hero with a large marquee, studio intro, featured project cards with video, an embedded full-screen 3D room and a contact section.
- **Interactive 3D room**: an isometric home office rendered in the browser, with camera zoom transitions and video playing on the screens.
- **Light and dark rooms**: a toggle switches between two lit versions of the room, and the site theme follows.
- **Pages opened from the room**: About, Portfolio, Design work, Visualization work, Resume, Insight and Contact, each with a page transition.
- **Content editor**: a local editor for texts and media, available during development.
- **Performance**: three.js is code-split, video and the 3D scene load only when needed, and models use compressed KTX2 textures. The author's Lighthouse performance score went from 39 to 95.
- **Responsive** layout with Lenis smooth scrolling.

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

Taken from a local production build.

**Landing page**

| Hero | Studio intro |
|---|---|
| ![](assets/screenshots/01-hero.png) | ![](assets/screenshots/02-about.png) |
| **Featured work** | **Featured work** |
| ![](assets/screenshots/03-work-1.png) | ![](assets/screenshots/04-work-2.png) |
| **Featured work** | **Contact** |
| ![](assets/screenshots/05-work-3.png) | ![](assets/screenshots/08-contact.png) |

**3D room**

| Dark room | Light room |
|---|---|
| ![](assets/screenshots/06-3d-room-dark.png) | ![](assets/screenshots/07-3d-room-light.png) |

**Pages**

| About | Visualization work |
|---|---|
| ![](assets/screenshots/09-about-page.png) | ![](assets/screenshots/10-visualization.png) |
| **Design work** | **Portfolio** |
| ![](assets/screenshots/11-design.png) | ![](assets/screenshots/12-portfolio.png) |
| **Resume** | **Insight** |
| ![](assets/screenshots/13-resume.png) | ![](assets/screenshots/14-insight.png) |
| **Contact** | |
| ![](assets/screenshots/15-contact-page.png) | |

**Mobile**

| Home | About | Portfolio |
|---|---|---|
| ![](assets/screenshots/m-home.png) | ![](assets/screenshots/m-about.png) | ![](assets/screenshots/m-portfolio.png) |

## Tech stack

| Area | Technology |
|---|---|
| UI | React 19, React Router 7, Sass |
| 3D | three.js with React Three Fiber and drei, KTX2 textures |
| Motion | GSAP, Framer Motion, Lenis |
| State | Zustand |
| Build and hosting | Vite 6, Vercel |

## Credits

- The 3D room scene and models come from the open-source **Daniel's Home Office Portfolio** project and its [video tutorial](https://youtu.be/aNJN8h_QsPA).
- 3D assets in that scene are by their original authors on Sketchfab and Blender Market (keyboard by Oscarherry3d, mouse by LagzDesign, books by Spookyghostboo and Naira, magazines by Mfb64, water bottle by Igrium).
- Photos by Marc Mueller (Pexels), Daniel McCullough and R ARCHITECTURE (Unsplash).

Built on top of the template:
- the landing page;
- Zidha Studio content and branding;
- the content editor;
- the site-wide light and dark theme;
- performance work;
- mobile fixes.

## Author

**Alvin Ahmad** · [github.com/qalvinahmad](https://github.com/qalvinahmad)
