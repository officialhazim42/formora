# Formora

Formora is a free, browser-based form filler for PDF, Word, and image forms. It helps you detect or place fields, enter text, add photos and signatures, and save the completed form.

**No account required. Your documents are processed in your browser and are not uploaded to a Formora server.**

## At a glance

- **Repository:** [officialhazim42/formora](https://github.com/officialhazim42/formora)
- **Website:** [Formora on GitHub Pages](https://officialhazim42.github.io/formora/)
- **Portfolio:** [haxim.vercel.app](https://haxim.vercel.app)
- **Email:** [hazimbashir.dev@gmail.com](mailto:hazimbashir.dev@gmail.com)
- **Languages:** English, Hindi, Bengali, Marathi, Tamil, Telugu, and Gujarati
- **Price:** Free; no payments or sign-up
- **Project format:** A single self-contained HTML page

The app is published as a static GitHub Pages site from the `main` branch.

## Screenshots

### Form editor

![Formora home page and editor](screenshots/homepage.png)

### Contact details

![Formora contact page with email and portfolio](screenshots/contact-details.png)

## Features

### Open a form

Choose a file or drag and drop it onto the page. Formora accepts:

- PDF documents
- Word `.docx` documents
- Form images, including JPG, PNG, and WebP

The editor can find many existing fields in PDFs, Word documents, and clear, straight scans. If a field is missed, you can add text or another mark manually. Use the built-in blank sample form or filled example to try the editor without supplying your own document.

### Fill and edit

The editor includes tools for selecting and moving items, typing text, entering box-by-box numbers, marking ticks/crosses/dots, adding dates, drawing with a pen, highlighting, applying whiteout, drawing boxes and lines, and adding photo, signature, or text fields.

Photo editing includes cropping, rotation, and brightness adjustment. Signatures can be drawn, typed, or uploaded as an image. You can also undo and redo changes, zoom, fit the page to width, move to the next empty field, clear entries, and use the editor full screen.

Keyboard shortcuts include:

| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Delete` | Remove the selected item |
| `Ctrl+D` | Duplicate the selected item |
| Arrow keys | Move the selected item |
| `Shift` + arrow keys | Move the selected item by a larger step |
| `Esc` | Deselect |

### Save or export

Use **Save / Download** to export:

- A flattened PDF for submission
- A refillable PDF
- PNG or JPG images
- A Formora draft that can be reopened to continue later

Exports can include all pages or only the current page. For multiple image pages, choose separate files in a ZIP or one long image. Image quality can be adjusted before downloading.

## Getting started

### Run the app locally

The app has no package installation or build step. From the repository directory, you can either open `index.html` in a modern browser or start a local static server:

```powershell
python -m http.server 8000
```

Then visit <http://localhost:8000>. JavaScript must be enabled for the editor to work.

## Privacy and data handling

- Formora processes opened forms, entered text, photos, and signatures in the browser. The app does not have an upload server, account system, or database for document contents.
- Work in the editor is not automatically saved. Closing or reloading the page clears it, so download a finished file or draft before leaving.
- A draft contains the original form and the entries, photos, and signatures added to it. Treat the draft as sensitive; anyone with the file may be able to read its contents.
- The site stores the consent choice in browser storage, and stores the selected language only when language storage is allowed. It does not include analytics or advertising code.
- The site itself may not receive your documents, but the provider hosting the website may log ordinary connection data such as your IP address and browser type.

## Known limitations

- Automatic field detection may miss fields. Use the manual editing tools to add or correct them.
- Legacy XFA/Adobe LiveCycle form fields are not detected.
- A signature added in Formora is an image, not a certificate-based digital signature.
- Password-protected PDFs require their password to open. When saved, their pages are flattened into images in a new PDF.
- Refillable PDF fields accept English letters and digits. For other scripts, use the flattened PDF export.
- Work is cleared when you close or reload the page unless you first save a draft or export.

## Accessibility and languages

The page provides a skip link, labeled controls, keyboard-operable editing tools, and responsive layouts for desktop and mobile screens. The interface is available in English, Hindi, Bengali, Marathi, Tamil, Telugu, and Gujarati. Some policy and contact content may be shown in English when a translation is not available.

## Social sharing previews

The page declares SEO, Open Graph, and Twitter/X metadata with the canonical Pages URL. The preview and icon files are committed at the repository root and are served over HTTPS:

- [x] `og-image.png` - 1200 x 630 social preview image
- [x] `favicon.ico` and `favicon-32x32.png` - browser icons
- [x] `apple-touch-icon.png` - 180 x 180 home-screen icon

Once the latest commit finishes deploying, these public asset URLs should be available:

- <https://officialhazim42.github.io/formora/og-image.png>
- <https://officialhazim42.github.io/formora/favicon.ico>
- <https://officialhazim42.github.io/formora/favicon-32x32.png>
- <https://officialhazim42.github.io/formora/apple-touch-icon.png>

### Preview verification checklist

1. Confirm each asset URL above opens over HTTPS and the OG image is 1200 x 630.
2. Paste the website URL into a private WhatsApp chat to check the generated card. WhatsApp may cache previews; after a metadata change, wait for a recrawl or test with a fresh URL.
3. Use the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) to inspect and request a scrape, and the [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) to refresh LinkedIn's preview.
4. Paste the URL into Discord and X to confirm their cards display the title, description, and image. Scrapers can take time to refresh cached metadata.

## Repository contents

```text
Formora/
├── index.html                 # App, styles, translations, and bundled libraries
├── README.md                  # Project and usage guide
├── og-image.png               # 1200 x 630 Open Graph/Twitter preview
├── favicon.ico
├── favicon-32x32.png
├── apple-touch-icon.png
└── screenshots/
    ├── homepage.png
    └── contact-details.png
```

The application, styles, fonts, and JavaScript libraries are bundled in `index.html`, so no build system or package manager is required. Third-party license notices are available from the app's **Licences** page. This repository does not currently include a separate project-level license file.

## Contact

- **Email:** [hazimbashir.dev@gmail.com](mailto:hazimbashir.dev@gmail.com)
- **Portfolio:** [haxim.vercel.app](https://haxim.vercel.app)

Send questions, complaints, accessibility feedback, or data-related requests by email.
