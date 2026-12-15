---
name: PdfViewer
description: PDF viewer built on the browser's own PDF viewer, with the file name and size, a jump to a page, open in a new tab, download, print, full screen and a clear fallback on phones and tablets
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:46
updated: 2026-12-15 13:38
jcomponent: v20
---

# PdfViewer

Shows a PDF inside the page with the viewer that the browser already has (no pdf.js, no external files) and adds a toolbar of its own: the name and the size of the file, a field to jump to a page, open in a new tab, download, print and full screen. While the file loads it shows a spinner, when it cannot be shown it shows why, and where the browser cannot embed PDFs it shows a card with **Download** and **Open in a new tab**.

The model is the document:

- a URL `String` (`/files/report.pdf`, `https://...`),
- a data URL `String` (`data:application/pdf;base64,...`),
- a `Blob` or a `File` (from an `<input type="file">`, a `fetch()` or generated in the page). The name of a `File` is used as the file name.

An empty model (`null`, `undefined`, `''`) shows the `empty` text. The component never writes the model.

__What the browser's viewer does and what the component does__:

- Zoom, scrolling, thumbnails, search in the text, rotation, the forms of the PDF and the viewer's own toolbar belong to the browser and look different in Chrome, Edge, Firefox and Safari. The component cannot read the page that is shown or the zoom.
- The page jump sets `#page=N` on the frame (supported by Chrome, Edge, Firefox and Safari). The field does not follow the scrolling of the viewer: it is a jump, not a page counter.
- The number of pages next to the field is read from the file when it is possible (`/Count` of the page tree); in PDFs with compressed object streams it cannot be read and is not shown.
- **Phones and tablets**: Android browsers and Safari on iPhone and iPad cannot show a whole PDF inside a page (they show nothing, or only the first page as an image). There the component shows the card with **Download** and **Open in a new tab**, and the system viewer opens the file. The same card is shown when `navigator.pdfViewerEnabled` is `false` (for example when the user turned the viewer off and PDFs are downloaded) and always with `inline:false`.
- **Sandboxed iframes**: browsers do not show their PDF viewer inside an iframe with the `sandbox` attribute (Chrome blocks it), so there the component shows the card too. **Download** works when the iframe has `allow-downloads`; **Open in a new tab** needs `allow-popups` and `allow-popups-to-escape-sandbox`, because a new tab opened from a sandbox keeps the sandbox and cannot show the PDF either.

__How the document is loaded__:

- A `Blob`, a `File` and a data URL become a Blob URL of the instance (type `application/pdf`); it is revoked when the model changes and in `destroy`. The first bytes are checked: a file that is not a PDF shows the `notpdf` text instead of being downloaded by the browser.
- A URL is downloaded with `fetch()` when the server allows it (the same origin or CORS): then the loading and the errors are real (`404` shows `error` with a link to the URL), the size and the page count are known, it can be printed and the PDF is shown even when the server sends it as an attachment. When `fetch()` is not allowed (another origin without CORS, or a page opened from `file://`), the URL goes to the frame as it is: the browser decides, the loading ends with the `load` event of the frame and an error page of the server cannot be detected.
- **Print** prints the frame (`contentWindow.print()`). A URL of another origin cannot be printed from the page: it opens in a new tab, where the user prints it.
- **Download** is a link with `download`: the browser uses the `name` for a Blob or a URL of the same origin; for a URL of another origin it may use the name sent by the server.
- **Full screen** shows the toolbar and the document on the whole screen (the button says `exitfullscreen` and `Escape` closes it). It is hidden where the browser has no full screen for elements (iPhone).

__Accessibility__:

- The component is a `region` named by the label (the content of the tag) and the file name; the frame has the file name as its `title`.
- Every button has an accessible name and a tooltip from the configuration, the page field has a label, the loading and the errors are announced politely, and the focus is visible. The links of the card and of the toolbar are real links (they can be opened with the middle button or the context menu).
- The PDF inside the frame is as accessible as the viewer of the browser and the PDF (tagged PDFs are read by screen readers in Chrome, Edge and Firefox).
- Sizes and numbers are formatted with `Intl` in the language of the page or `locale`.
- Dark mode, forced colours (high contrast) and reduced motion are supported. The page of the PDF stays as it is (the dark mode of the viewer depends on the browser).

__Configuration__:

- `name {String}` the file name shown and used to download; empty takes the name of the `File` or the last part of the URL, or `document.pdf` (default: `''`)
- `height {Number}` the height of the document in pixels; the card of the empty, error and fallback states takes only the height it needs (default: `480`)
- `inline {Boolean}` shows the document inside the page when the browser can; `false` always shows the card with download and open (default: `true`)
- `locale {String}` a language for the size and the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `open {String}` the accessible name of the open button and the text of the card button (default: `Open in a new tab`)
- `download {String}` the accessible name of the download button and the text of the card button (default: `Download`)
- `print {String}` the accessible name of the print button (default: `Print`)
- `fullscreen {String}` the accessible name of the full screen button (default: `Full screen`)
- `exitfullscreen {String}` the accessible name of the button in full screen (default: `Exit full screen`)
- `page {String}` the label of the page field (default: `Go to page`)
- `pages {String}` the number of pages next to the field, `{0}` is the number (default: `of {0}`)
- `loading {String}` the text while the document loads (default: `Loading the document…`)
- `empty {String}` the text without a document (default: `No document`)
- `error {String}` the text when the document cannot be loaded (default: `The document could not be loaded.`)
- `notpdf {String}` the text when the file is not a PDF (default: `The file is not a PDF document.`)
- `unsupported {String}` the text of the card where the browser cannot show the PDF (default: `This browser cannot show PDF documents inside the page. Open it or download it.`)

__Good to know__:

- A `:` in a value of the `config` attribute is escaped as `\:`. Long URLs and data URLs belong in the model, not in `config`.
- The texts can be changed in runtime: `SETTER('pdfviewer/reconfigure', 'download:Descargar;print:Imprimir')`.
- The example builds its PDFs in the page, so it works offline.
- jComponent v20, no dependencies.
