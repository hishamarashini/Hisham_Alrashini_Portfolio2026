# Hisham Al Rashini — Portfolio

A responsive portfolio redesign focused on graphic design, web design/development and digital marketing.

## Open the website
Open `index.html` in a browser. For best results, use VS Code with the Live Server extension.

## Project structure
- `index.html` — homepage content and main sections
- `pages/` — separate service portfolio pages, including film editing and video
- `assets/css/style.css` — all website styling, colours, spacing and responsive rules
- `assets/js/main.js` — navigation, project filters, image preview and current year
- `assets/js/page.js` — image preview and current year for service pages
- `assets/images/` — project images and original image assets
- `assets/videos/` — your MP4 intros, promotional films and social media edits
- `assets/documents/` — downloadable CV and other documents

## How to update the site
### Change text
Open `index.html` and edit the text inside the relevant section. The main areas are marked with HTML comments and clear section IDs.

### Add a project to the homepage
1. Copy the image into `assets/images/`.
2. Open `index.html` and find `<div class="project-grid" id="projectGrid">`.
3. Copy one `<a class="project-card">...</a>` card and update:
   - image path and image alt text
   - `data-category` (`graphic`, `web`, or `print`)
   - `data-title`
   - project category, title and number
4. The category filters and image preview work automatically.

### Add film intros and marketing videos
1. Put each MP4 video inside `assets/videos/`.
2. Open `pages/film-editing.html`.
3. Find the video card you want to update and change the filename in its `<source src="../assets/videos/your-video.mp4">` line.
4. To add another video, copy one complete `<article class="film-video-card">...</article>` block and change its title, category and video filename.
5. Keep the video in MP4 format for broad browser support. The supplied project ZIP contains the video page and sample filename references, not your actual video footage.

### Add a project to a service page
Open `pages/graphic-design.html`, `pages/web-development.html` or `pages/digital-marketing.html`, then copy an existing project card and update its image, title and description.

### Change colours or fonts
Open `assets/css/style.css`. The main colours are at the top in `:root`:
- `--bg` background
- `--panel` card background
- `--text` main text
- `--muted` secondary text
- `--accent` copper accent
- `--accent2` light accent

### Change email or social links
Find the `CONTACT` section in `index.html`. The current email is `hishamrashini@gmail.com`. Update the `mailto:` link and visible address together if you change it.

### Update the CV
Replace `assets/documents/Hisham-Al-Rashini-CV.pdf` with your latest CV using the same filename, or update the link in `index.html`.

## Notes
- No build tools or frameworks are required.
- Google Fonts are loaded online; the site still has fallback fonts.
- The site uses the original image assets from the supplied ZIP. Some original PSD/PDF files remain in `assets/images/` as source material; browsers may not display PSD files.
- The old PHP mail script was not carried over because it was insecure and did not provide a proper validated contact workflow. The redesigned page uses a direct email link instead.
