# CrossApp — Bidirectional Cross-Platform Application Converter

CrossApp is a browser-based prototype that explores how an existing application can be assessed and migrated between web and mobile development environments.

**Project author:** Devansh Rawat  
**Format:** Single-file HTML application  
**Project status:** Academic / portfolio prototype

## What it does

CrossApp presents two migration paths:

- **Web → Mobile:** React, Vue, or Angular source projects toward a React Native + Expo starter.
- **Mobile → Web:** React Native or Ionic source projects toward a React + Vite Progressive Web App starter.

The user uploads a project ZIP. CrossApp previews its file tree, extracts a bounded selection of source files, runs a seven-step analysis workflow, and displays a migration report.

## Features implemented in the supplied source

- ZIP upload with drag-and-drop support and file-tree preview.
- Selectable web-to-mobile and mobile-to-web conversion directions.
- Seven-step progress interface with a timestamped activity log.
- Rule-based compatibility report with a 0–100 score, category breakdown, detected issues, fixes, and recommendations.
- Example before-and-after code migration snippet.
- Downloadable starter-project ZIP using built-in templates when AI generation is unavailable.
- Exportable conversion report through the browser print dialog.
- Recent conversion history stored in browser local storage.
- Responsive mobile input/output tabs and light/dark theme toggle.
- Optional GitHub Contents API push flow.

## Technology

- HTML5 and CSS3
- Vanilla JavaScript (ES2022)
- JSZip 3.10.1 (loaded from a CDN)
- Browser local storage and file APIs
- Anthropic Messages API integration point
- GitHub Contents API integration point

## Run locally

1. Download `CrossApp_Source.zip` from this directory.
2. Extract the archive.
3. Open `CrossApp_Source/CrossApp_Source.html` in a modern browser.
4. Use a ZIP containing a sample web or mobile project to explore the interface.

An internet connection is required for the JSZip CDN dependency. The app runs in the browser and does not require a build step or local server for its supplied interface.

## Current prototype limitations

These points are important when evaluating the current source honestly:

- The supplied source attempts to call the Anthropic Messages API, but the requests do not include API authentication headers or an API-key configuration flow. The request therefore cannot be treated as a working authenticated Claude integration as shipped. The app catches request failures and falls back to its built-in rule-based analysis and starter templates.
- The seven-step progress display includes simulated delays; it is a user-facing workflow and should not be interpreted as seven independent production conversion services.
- Generated starter projects are scaffolds. They require developer review, dependency validation, platform-specific implementation, and testing before production use.
- The GitHub push panel accepts a personal access token in the browser and sends requests directly to GitHub. Do not enter a broad-scope or long-lived token into a public deployment. A production implementation should use a secure server-side integration or an appropriately scoped authorization flow.
- The source has not been presented as a production-grade automatic code converter. Its report and template outputs are intended as migration guidance and a starting point for engineering work.

## Repository contents

- `CrossApp_Source.zip` — original uploaded source package, preserved for review.
- `README.md` — project overview, implementation notes, and current limitations.
- `index.html` — portfolio-friendly project overview page.

## Potential next engineering steps

1. Add a secure server-side API proxy for AI analysis and generated code.
2. Replace direct personal-access-token entry with a least-privilege GitHub App or OAuth flow.
3. Add automated tests for project parsing, compatibility rules, and generated file structures.
4. Add real sample projects and record repeatable test results for each supported migration path.
5. Validate generated projects with platform builds and runtime tests.

---

This repository documents the supplied prototype source; feature descriptions above refer to the included implementation and identify limitations where functionality is currently a fallback or integration point.
