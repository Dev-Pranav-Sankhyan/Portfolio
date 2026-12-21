# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page personal portfolio in plain HTML, CSS and vanilla JavaScript: `index.html`, `style.css`, `script.js`, plus assets in `images/`. There is no build step, package manager, linter or test suite, and no framework or CSS library may be added (an explicit requirement).

## Running it

```bash
python3 -m http.server 4173
```

`.claude/launch.json` defines the same server as the `portfolio` preview. Test JavaScript behaviour over HTTP: the Claude browser pane's `file://` preview inlines `style.css` but does not run `script.js`, so the page looks half-broken there (content hidden by the reveal animation, menu dead) even when nothing is wrong.

## How the three files fit together

**The `.js` class gates everything interactive.** An inline script in `<head>` adds `js` to `<html>` and sets `data-theme` before first paint. CSS only hides `.reveal` content, shows the theme/menu buttons, and turns the nav into a mobile dropdown under `.js`. Without JavaScript the page is fully readable and the nav links stay inline. The `onerror` on the `script.js` tag removes `js` if the file fails to load, so content never stays hidden. Keep this contract when adding anything that starts hidden.

**Theme.** Colours exist only as custom properties in `:root` and `[data-theme="dark"]` at the top of `style.css`. The theme follows `prefers-color-scheme` until the visitor clicks the toggle, after which `localStorage['theme']` wins. The background hex values are duplicated in three places that must stay in sync: the CSS tokens, `<meta name="theme-color">`, and `applyTheme()` in `script.js`.

**Navigation.** `script.js` builds the section list from the nav's `href="#id"` links, so a section is highlighted only if it has a nav link (Interests deliberately has none). Adding a nav item is just another `<li><a href="#id">`. The mobile breakpoint is `max-width: 720px` in CSS and is mirrored as `min-width: 721px` in `script.js` (closes the menu on resize): change both together.

**Section pattern.** Every content section is `section.section#id > .container.section-grid > h2.section-label + .section-content`. At ≥880px this becomes a two-column layout with the small monospace label sticky on the left. Scroll-in animation is opt-in: add the `reveal` class, and stagger with an inline `style="--d: 80ms"`. Motion is disabled under `prefers-reduced-motion`.

**Project media.** A project's `figure.project-media` holds either an `<img>` with explicit `width`/`height` (16:10 frame, `object-fit: cover`) or, with the `project-media--video` modifier, a 16:9 YouTube embed via `youtube-nocookie.com`. The `.placeholder` styles remain for projects without media.

## Design rules from the original brief

- Minimalist, editorial look: whitespace, restrained type (Inter, weights 400/500/600 only), minimal borders and shadows.
- Palette is fixed: `#FAFAF9` background, `#171717` text, `#737373` secondary, `#E5E5E5` borders, `#2563EB` accent (lighter equivalents in dark mode). Do not introduce new colours.
- Avoid gradients (beyond the 1px link underline), glassmorphism/blur, glows, heavy rounding, decorative elements, skill progress bars or proficiency percentages.
- Every element should earn its place. Prefer removing to adding.

## Content conventions

- The site presents its owner by their real name, Pranav Sankhyan (title, logo, hero, JSON-LD, footer, favicon "P"). "Ikagai" is their game name and is no longer used on the site.
- The full resume is served as `resume.pdf`, linked from the Contact list and the footer.
- Copy is in British English ("specialising", "colour").
- Don't invent facts about the owner or projects. Pith's technology tags (HTML5, CSS3, Python) were a guess the owner has not confirmed.
- The owner asked for project cards to have no GitHub/Live Demo buttons.
- Still open: `og:url` and `og:image` (marked `TODO` in `<head>`) once the site is deployed.
