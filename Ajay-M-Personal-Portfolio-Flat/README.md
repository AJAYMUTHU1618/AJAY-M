# Ajay M — Personal Portfolio

A responsive, accessible personal portfolio built with plain HTML, CSS and vanilla JavaScript. The visual direction is adapted from the supplied Folio 2019 template: warm orange accents, bold typography, playful illustrated character assets and interactive motion. The page content is based on the supplied resume only.

## Project structure

All files are intentionally kept in the project root. There are no `images/`, `assets/`, `css/`, `js/`, `src/` or other asset folders.

- `index.html` — page markup and portfolio content
- `style.css` — responsive styles, animations and visual theme
- `main.js` — mobile navigation, current year and contact-form behavior
- `resume.pdf` — PDF copy of the supplied resume content
- Image, icon and favicon files — copied from the supplied template and referenced by relative root paths

## Run locally

No build step or package installation is required.

1. Extract the ZIP.
2. Open `index.html` in a browser, or run a local static server from this folder:
   - Python: `python -m http.server 8000`
   - Then visit `http://localhost:8000`

## Resume file note

The uploaded resume source in this conversation was a DOCX file, not an original PDF. `resume.pdf` is a PDF export of that supplied DOCX content, carried forward from the earlier portfolio package. It is not claimed to be an independently uploaded original PDF. Replace it with the original PDF if you have one; keep the filename `resume.pdf` so the download links continue to work.

## Contact integrations

- Email: `ajay@gmail.com` (from the resume), using a `mailto:` link.
- Phone: `+91 9087024575` (from the resume), using a `tel:` link.
- LinkedIn: the resume only says `Profile URL`; no clickable profile is fabricated.
- GitHub: no GitHub URL appears in the resume, so no profile link is shown.
- Contact form: validates required fields and email format, then opens the visitor's default email application with a prefilled message addressed to the resume email. It does not send messages directly or claim a server-side success. A backend or email service is required for direct form submission.

## Customize

- Edit `index.html` to update profile content and contact details.
- Replace or add supplied images in the project root and reference them with `./filename.ext`.
- Keep the resume download href as `./resume.pdf`.
- All local references are relative to the root, so the site can be hosted from the project root on static hosting such as Vercel.

## Deployment

For Vercel, deploy this folder as a static site with the project root set to this directory. No framework preset or build command is needed; the output directory is the project root (or leave build settings empty for static HTML). After deployment, verify that `/resume.pdf` returns `Content-Type: application/pdf` and begins with a PDF signature (`%PDF-`).

## Verification

The project is self-contained and uses no JavaScript packages. Check local assets and links by serving the root folder and opening the site in a browser. The resume download links point to `./resume.pdf`.
