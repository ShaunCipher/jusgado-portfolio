# Repository Directory Structure — `jusgado-portfolio`

## Root Files
* `index.html` — Primary dual-mode entry point (`?mode=pro` / `?mode=personal`)
* `privacy.html` — Data Privacy Act (RA 10173) disclosure notice
* `terms.html` — Terms of Service, IP ownership, and warranty disclaimer
* `README.md` — Project overview and setup documentation
* `STRUCTURE.md` — Directory architecture reference
* `.gitignore` — Excluded OS, editor, and raw media files
* `LICENSE` — MIT License for source code

## `assets/` (Static Media & Exports)
* `assets/docs/` — Downloadable CV / Resume PDF
* `assets/images/projects/` — Screenshots and thumbnails for case studies
* `assets/images/photography/` — Optimized `.webp` Nikon D3200 photography
* `assets/images/art/` — Optimized `.webp` digital illustrations and creative graphics
* `assets/notebooks/` — Standalone HTML exports of `.ipynb` data analytics notebooks

## `css/` (Modular Stylesheets)
* `css/shared/`
  * `base.css` — CSS reset, typography rules, grid system, and layout utilities
  * `navbar.css` — Top navigation bar and `[ PRO | PERSONAL ]` toggle switch
  * `footer.css` — Global footer and legal/social links
  * `modal.css` — Reusable modal/drawer styles for case study details
* `css/pro/`
  * `pro-theme.css` — Editorial light/slate color tokens and professional typography
  * `case-studies.css` — Featured project cards and `.ipynb` showcase layout
  * `cert-vault.css` — Searchable and filterable certification grid/table styles
  * `honors.css` — DOST Scholarship and Dean's List highlight cards
* `css/personal/`
  * `personal-theme.css` — Expressive dark/high-contrast accent tokens for ShaunCipher mode
  * `gallery.css` — Masonry/grid layout and lightbox viewer for photography and art
  * `hobbies.css` — Gaming, manga, and "Now" status shelf cards
  * `sandbox.css` — Creative coding and experimental UI showcase styles

## `js/` (Modular Vanilla JavaScript)
* `js/shared/`
  * `mode-switcher.js` — Handles Professional/Personal state toggle, URL query sync, and `localStorage`
  * `dom-utils.js` — Safe DOM element builders and XSS-safe text rendering helpers
  * `contact-form.js` — Client-side validation and static form submission handler
* `js/pro/`
  * `render-projects.js` — Renders completed case studies and in-progress build pipeline
  * `cert-filter.js` — Category tag filtering and keyword search for certifications
  * `notebook-viewer.js` — Handles `.ipynb` HTML preview modals/embeds
* `js/personal/`
  * `render-gallery.js` — Renders photography and visual art items from JSON
  * `lightbox.js` — Full-screen image modal with EXIF/gear metadata display
  * `render-hobbies.js` — Renders gaming, manga, and current status cards

## `data/` (Structured JSON Content Registries)
* `data/pro/`
  * `projects/projects.json` — Master index of completed and in-progress project metadata
  * `projects/completed/`
    * `bingo-display-board.json` — Completed web application case study data
  * `projects/in-progress/`
    * `task-terrarium.json` — Active/upcoming build pipeline data
  * `honor/`
    * `deans-list.json` — Dean's List academic standing records
    * `scholarship.json` — DOST-SEI Scholarship details
  * `certifications/`
    * `data-analytics.json` — Data Science, Python, SQL, and BI certifications
    * `programming-systems.json` — Web, software engineering, and systems certifications
    * `other-certs.json` — Additional technical and academic credentials
* `data/personal/`
  * `photography.json` — Nikon D3200 gallery entries, categories, and EXIF notes
  * `art.json` — Digital/traditional artwork entries and tool notes
  * `hobbies.json` — Gaming and manga shelf entries
  * `now-status.json` — Current activity/status widget data