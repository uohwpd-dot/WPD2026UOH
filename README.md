# World Photography Day 2026 — Website

Static site for the **3rd Edition of World Photography Day**, Department of Communication, University of Hyderabad. Plain HTML/CSS, no build step — ready for GitHub Pages.

## Pages

| File | Section |
|---|---|
| `index.html` | Home — hero, highlights, key dates |
| `contest.html` | Photo Contest 2026 — entry fee, awards, rules |
| `expo.html` | Camera expo brands + talks & workshops |
| `gallery.html` | 2025 highlights gallery (photos from the zip) |
| `sponsorship.html` | Sponsorship categories & benefits |
| `contact.html` | Venue, contact, register |

## Publish it with GitHub Pages

1. Create a new repository on GitHub (e.g. `wpd-2026`).
2. Upload **everything in this folder** — all `.html` files plus the `assets/` folder — keeping the same structure. Easiest way:
   - On the repo page, click **Add file → Upload files**, drag in all the files/folders, then **Commit changes**.
   - Or, from a terminal:
     ```
     git init
     git add .
     git commit -m "World Photography Day 2026 site"
     git branch -M main
     git remote add origin https://github.com/<your-username>/wpd-2026.git
     git push -u origin main
     ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set branch to `main` and folder to `/ (root)`, then **Save**.
6. GitHub gives you a live URL after a minute, typically:
   `https://<your-username>.github.io/wpd-2026/`

That's it — no build tools, frameworks, or server needed.

## Editing content

- Text: open any `.html` file and edit directly — the visible copy sits in plain `<p>`, `<h1>/<h2>`, and `<div class="card">` tags.
- Colors/fonts: all defined once as CSS variables at the top of `assets/css/style.css` (`--black`, `--red`, `--cream`, `--brass`, etc.) — change a variable and it updates across every page.
- Nav links: the `<nav class="nav site-header">` block near the top of each file — add/remove/reorder `<a href="...">` entries there.
- Contact details: `contact.html` has a placeholder note — **double-check the email and phone number** before publishing (the source doc flagged both as unconfirmed).

## Gallery

`gallery.html` uses **all 37 photos** you provided in the zip — every DOP Senthil Kumar (Chief Guest) shot, all photo-walk, exhibition, speaker-session, Shutter Society, and event-moment images — resized and compressed for the web, stored in `assets/img/gallery/`. They're organized into sections (Chief Guest, Photo Walks, Speaker Sessions, Shutter Society, Student Exhibition, Event Moments) and each opens in a full-size lightbox on click.

Three of the same photos are also reused as banner/feature images on `index.html`, `contest.html`, `expo.html`, `sponsorship.html`, and `contact.html` (in `assets/img/feature/`), so photos appear across every page, not just the gallery.

To add more photos for 2026: drop new images into `assets/img/gallery/`, then copy one `<a class="gallery-item">...</a>` block and one matching `<div class="lightbox">...</div>` block in `gallery.html`, updating the filename, `id`, and caption.
