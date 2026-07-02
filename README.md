# Interior Design Company — Website

A 5-page static site: Home, Portfolio, Services, About, Contact.
Plain HTML/CSS/JS — no build step, no framework. Built to host free on GitHub Pages.

## View it online in a few minutes (before you have a domain)

1. Go to [github.com](https://github.com) and create a **new public repository** (e.g. `interior-design-site`).
2. Upload all the files in this folder to that repository, keeping the folder structure
   (`css/`, `js/`, `images/` should stay as folders, not get flattened).
   - Easiest way: on the repo page, click **Add file → Upload files**, then drag in everything.
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment," set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. Wait 1–2 minutes, then refresh that page — GitHub will show your live URL, something like:
   `https://your-username.github.io/interior-design-site/`

That URL works immediately with no domain purchase required. When you do buy a domain later,
you can point it at this same GitHub Pages site in your repo's Pages settings (add it under
"Custom domain") — nothing else about the site needs to change.

## Before you launch — things to personalize

- **Business name**: currently set to "Interior Design Company" as a placeholder in every
  page's `<title>` and in the nav wordmark (`<a href="index.html" class="wordmark">`). Find and
  replace that text across all 5 HTML files once you've settled on a real name.
- **Contact form**: `contact.html` uses [Formspree](https://formspree.io) (free) to actually send
  form submissions to your inbox — GitHub Pages can't run a backend. Sign up, create a form, and
  replace `YOUR_FORM_ID` in `contact.html` with your real form ID. Until then the form won't send.
- **Email & phone**: placeholder values in `contact.html` (`hello@interiordesigncompany.com` and
  `(000) 000-0000`) — swap for your real ones.
- **Project names & locations**: portfolio and homepage project cards use placeholder titles
  (e.g. "Sage & Oak Kitchen") and a generic "Northeast, USA" location — swap in real project
  names, cities, and any project descriptions you'd like to add.
- **Bio**: `about.html` has a first-draft bio in an editable comment block — make it sound like you.
- **More photos**: drop new images into `images/`, then reference them with an `<img src="images/yourfile.jpg">`
  inside a `<div class="photo">` wrapper anywhere you want a new photo (project cards, feature sections).

## File structure

```
index.html        Home
portfolio.html     Portfolio (filterable project grid)
services.html      Services + process
about.html         About
contact.html       Contact form + info
css/styles.css     All styling (colors/fonts as CSS variables at the top)
js/main.js         Mobile nav, footer year, portfolio filter
images/            Your project photos
```

## Design notes

Palette and type are pulled from the uploaded project photos: warm paper background, sage
green (from the marble/tile in the work), brass (from hardware), and a small burnt-orange accent
echoing the lacquered built-in interior. Headlines are set in Fraunces (serif italic), body copy
in Inter, and small labels in JetBrains Mono for a considered, spec-sheet feel without leaning on
a heavy graphic motif — the photography carries the site.
