# Manisha Manandhar · Portfolio

Personal portfolio of Manisha Manandhar, full-stack engineer and UI/UX designer based in Banepa, Nepal.

**Live site:** https://manisha-mdr.github.io

## What's inside

```
index.html                    the whole site (HTML, CSS and JavaScript in one file)
img/portrait.jpg              hero portrait
img/life-1.jpg … life-4.jpg   "Day in my life" slideshow photos
preview.png                   link preview image for LinkedIn, WhatsApp and other apps
Manisha-Manandhar-Resume.pdf  resume opened by the "View resume" buttons
.nojekyll                     tells GitHub Pages to serve the files as they are
```

No build step and no dependencies: fonts load from Google Fonts, everything else is in `index.html`.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Editing

- **Projects:** search `const projects=` in `index.html`
- **Experience timeline:** search `const jobs=`
- **Certifications:** search `const certs=`
- **Stack bubbles:** search `const skills=` (size 1 to 3, colour `acc`, `dark` or `blue`)
- **Day in my life photos:** add files to `img/` and list them in `const days=`
- **Colours:** the `:root` line at the top of the `<style>` block

## Features

Editorial layout with a warm terracotta and sage palette, interactive tech-stack bubbles,
auto-playing photo slideshow, scroll animations, magnetic buttons, cursor labels,
and a small easter egg (try typing `hire` on the page). All motion turns off for visitors
who prefer reduced motion.
