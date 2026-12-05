# 1 in a Maximillion Experience — UX220 Assignment 3

This is Max Corbett's UX portfolio adapted for GitHub Pages. It includes a real **compiled Tailwind CSS v4 theme**, automatic OS/browser-based light/dark colors, and interactive hash-routed portfolio sections.

## Repository files

- `index.html` — portfolio (all photos/logos embedded, so no missing-image paths)
- `tailwind-theme.css` — compiled Tailwind v4 utility classes plus dark-mode and accessibility adjustments
- `theme.source.css` — AI-generated source theme used for Tailwind compilation
- `dark-accessibility.css` — source of dark-mode overrides and reduced-motion support
- `.nojekyll` — serve the static site as-is

## GitHub Pages deployment

1. Create **your own repository** from [rhildred/UX220assignment3starter](https://github.com/rhildred/UX220assignment3starter) using **Use this template**, or use your existing assignment repository (not the instructor's template repository).
2. Upload the files **from this folder** to the **root** of your own repository, replacing the original placeholder `index.html`. Keep `tailwind-theme.css` beside `index.html`.
3. Commit changes to `main`.
4. Go to **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Your project site typically uses `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`. Verify that navigation, media, and all pages work there.

## Rubric test checklist

- [ ] Public GitHub Pages link loads.
- [ ] Header navigation changes pages; test every project/experience link and keyboard Tab navigation.
- [ ] In browser DevTools, inspect an element and confirm Tailwind `dark:` and compiled utility classes from `tailwind-theme.css` are used.
- [ ] Test **dark and light mode** with DevTools Rendering → Emulate CSS media feature `prefers-color-scheme`, then check contrast and readability on each route.
- [ ] Verify content matches your **Lab 7 vision** (the design board itself must be compared manually; not supplied here).
- [ ] Install **axe DevTools** in Chrome/Edge. Open your deployed site → F12 → axe DevTools → Full Page Scan. Take a screenshot of results, then navigate to other sections and repeat. Fix issues, rerun and retain the final screenshot. **Do not submit fabricated screenshots.**
- [ ] Include screenshots of the page and axe results with your submission as your instructor requests.

## Accessibility notes

The site includes a skip link, semantic nav/main landmarks, keyboard-accessible project tabs, and visible focus styling. Automated testing with the actual axe extension is **not yet verified**. An automated passing result does not guarantee complete accessibility.

## Source file regeneration

The Tailwind theme was compiled using Tailwind CSS v4.1.10. The browser uses `prefers-color-scheme` automatically (Tailwind's default dark variant). Neither Tailwind Play CDN nor a JS dark-mode toggle is necessary on GitHub Pages.


## Theme selector

The header includes a **Theme** drop-down: System, Light, Dark. System is the default and follows the visitor's browser / OS preference with CSS `prefers-color-scheme`; Light and Dark override it. Changes are saved in localStorage where permitted, but the site still works when storage is unavailable. The selector is keyboard-accessible.
