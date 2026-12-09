# CrossApp v2.2 — Bidirectional Cross-Platform Application Converter

**Author:** Devansh Rawat  
**Project type:** Academic / portfolio prototype  
**Implementation:** Single-file browser application (HTML, CSS, Vanilla JavaScript)

CrossApp is a browser-based prototype for examining a source application ZIP and presenting migration guidance for two cross-platform paths:

- **Web → Mobile:** HTML / JavaScript / React-style web projects toward a React Native + Expo starter.
- **Mobile → Web:** React Native / Ionic projects toward a React + Vite PWA starter.

## Features present in the uploaded v2.2 source

- ZIP upload via file picker or drag-and-drop.
- Selectable Web → Mobile and Mobile → Web conversion directions.
- File tree preview using JSZip.
- Seven-step progress panel and timestamped activity log.
- Bounded ZIP inspection: skips common dependency/build folders; selects up to 20 candidate source files and reads excerpts up to 2,800 characters, skipping files of 14,000 characters or more.
- Compatibility report with framework / target labels, score, effort and complexity fields, issue list, recommendations, and before/after snippet.
- Built-in fallback report templates for both conversion directions. These templates are fixed examples, not a per-file analysis of the uploaded archive.
- Downloadable starter-project ZIP: the app first attempts an AI request and falls back to built-in template files when that request fails.
- JSON report download, copy-to-clipboard, and print-to-PDF export.
- Recent conversion history (up to 10 entries) in local storage.
- Dark / light theme toggle stored in local storage.
- Optional GitHub Contents API push interface.

## Technology

- HTML5 and CSS3
- Vanilla JavaScript (ES2022)
- JSZip 3.10.1 from cdnjs
- Browser File API, local storage, Clipboard API, and Print API
- Anthropic Messages API request code
- GitHub Contents API request code

## Run locally

1. Download the source file from this repository.
2. Save it as `CrossApp_Source.html` (remove the trailing `.txt` extension).
3. Open it in a modern browser.
4. Keep an internet connection available for the JSZip and Google Fonts CDN resources.
5. Upload a ZIP containing web or mobile project files, choose a direction, and run the report.

No build tools or app server are required for the supplied interface.

## Important implementation and security limitations

This is a prototype and should not be represented as a production-grade automatic code converter.

1. **AI authentication is incomplete.** The Anthropic requests send a JSON body with `Content-Type`, but do not include the required API authentication header, API version header, or an API-key configuration flow. As supplied, AI analysis and AI file generation will generally fail and use rule-based reports / built-in templates instead.
2. **Progress includes simulated steps.** The seven-step flow is a user-facing workflow; most steps use timed pauses rather than invoking seven separate conversion services.
3. **Fallback reports are static examples.** The app extracts selected source-file excerpts and attempts an AI request, but because authentication is incomplete it falls back to fixed framework labels, example issues, scores, summaries, and recommendations. The fallback does not use the extracted archive contents to compute a source-specific report.
4. **ZIP reading is bounded.** Only a limited number of files / character excerpts are considered; large files and dependency/build folders are skipped.
5. **Generated projects are scaffolds.** They need code review, dependency checks, platform-specific implementation, and build/runtime testing before use.
6. **GitHub token handling is not suitable for a public deployment.** The GitHub panel asks a user to paste a personal access token into the browser and sends it in client-side requests. Do not enter a broad-scope or long-lived token into a public or untrusted deployment. Use a secure server-side integration or an appropriately scoped GitHub App / OAuth flow instead.
7. **Dynamic HTML rendering needs hardening.** Some strings derived from ZIP paths, filenames, saved history, and report fields are interpolated into `innerHTML` without consistently escaping every field. A crafted project archive or report may therefore be able to inject markup / script into the page. Do not use this build with untrusted archives as a public multi-user service until all dynamic values are rendered as text or safely escaped and tested.

## Suggested next engineering steps

1. Replace browser-side AI calls with a secure authenticated backend proxy.
2. Replace the personal-access-token form with a least-privilege server-side GitHub App flow.
3. Escape / sanitize every untrusted string in file trees, activity logs, reports, history, and generated HTML.
4. Add tests for ZIP parsing, framework detection, compatibility rules, and starter-project generation.
5. Record test results against known sample projects and validate generated projects with platform builds.

---

This README describes the supplied HTML source and its current limitations. The project overview page is not a claim that every integration is operational.
