# Smart Resume Builder

A single-file résumé builder that runs in any browser. No account, server or build step.

**Open it:** download `index.html` and double-click it, or use the GitHub Pages link once Pages is turned on (see below).

## Features

- Live A4 preview with 9 layouts, 12 colours plus a custom colour, 8 fonts, 3 spacing options and adjustable section order
- Profile photo (round or square), or initials when no photo is uploaded
- Import an existing résumé from PDF, Word (.docx) or text
- Resume strength score with a "what to fix next" list
- Job tailoring: paste a job posting to see matched and missing keywords
- Use any chat AI (ChatGPT, Copilot, Gemini, Perplexity, Claude.ai) by copying a ready-made prompt and pasting the reply back; every change is reviewed before it is applied
- Print / Save as PDF, download as HTML, copy as plain text, undo

## Which AIs need a login?

| AI | Login |
|---|---|
| ChatGPT | Not required for basic use |
| Microsoft Copilot | Not required for basic use |
| Perplexity | Not required for basic use |
| Google Gemini | Usually requires a Google account |
| Claude.ai | Requires a Claude account |

Providers change these policies; this reflects late 2026. Whatever you paste into an AI is sent to that provider.

## Privacy

Your résumé is saved only in your own browser (localStorage). Nothing is sent anywhere unless you paste it into an AI yourself. Each visitor's data stays in their own browser.

## Publish with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is live at `https://<your-username>.github.io/resume-builder/`.

## Notes

- Fonts and the PDF/Word readers load from Google Fonts and cdnjs, so an internet connection is needed for those. Offline, the app falls back to standard fonts and you can paste résumé text instead.
- Scanned PDFs (images with no selectable text) and old `.doc` files can't be read.
