# CrossApp — Bidirectional Cross-Platform Application Converter

**Author:** Devansh Rawat  
**Project type:** Academic / portfolio prototype  
**Implementation:** Single-file HTML application

CrossApp is a browser-based prototype for examining a source application ZIP and presenting migration guidance for two cross-platform paths:

- **Web → Mobile:** React, Vue, or Angular projects toward a React Native + Expo starter.
- **Mobile → Web:** React Native or Ionic projects toward a React + Vite PWA starter.

## What is included in this source

- ZIP upload with browse and drag-and-drop support.
- A project file-tree preview that lists archive paths and file extensions.
- A seven-step progress interface for each selected conversion direction.
- ZIP inspection using JSZip. The current implementation prioritizes manifest / app entry files and reads up to 20 text files; each included file excerpt is limited to 2,800 characters, and files at or above 14,000 characters are skipped.
- A report with a framework guess, target framework, compatibility score, complexity / effort estimate, compatibility categories, detected issues, recommendations, and a before/after code sample.
- A built-in rule-based report used when AI analysis fails.
- A generated starter-project ZIP. When AI generation fails, the app creates a built-in template and includes a JSON conversion report.
- JSON report download / copy and a browser print-to-PDF action.
- A light / dark theme toggle and recent conversion history (up to 10 entries) stored in browser local storage.
- An optional GitHub Contents API push panel.
- Mobile input / output tabs for narrower screens.

## Technology

- HTML5 and CSS3
- Vanilla JavaScript (ES2022)
- JSZip 3.10.1 via CDN
- Browser File API, local storage, and print API
- Anthropic Messages API request code (currently incomplete as shipped)
- GitHub Contents API request code

## Run locally

1. Download the source package from the project author.
2. Extract the ZIP archive.
3. Open `CrossApp_Source.html` in a modern browser.
4. Connect to the internet so the JSZip CDN dependency can load.
5. Upload a ZIP containing a web or mobile source project and select a conversion direction.

No build step or local application server is required for the supplied single-file interface.

## Implementation notes and limitations

The supplied source should be presented as a prototype, not as a production-ready automatic converter.

- The Anthropic requests send a JSON body with a model and prompt but only set `Content-Type`. They do not include the required API authentication header or an API-key entry flow. AI analysis / generation will therefore generally fail when run as supplied and the app falls back to its rule-based report or built-in starter templates.
- The seven progress steps are an interactive UI workflow. Most steps use timed pauses to display progress; they are not seven separate production conversion services.
- The rule-based report contains fixed example compatibility findings and recommendations rather than a comprehensive semantic analysis of every file in a submitted application.
- The ZIP reader is deliberately bounded: it selects at most 20 candidate files, truncates included source excerpts, and skips sufficiently large files.
- Generated fallback starter projects are scaffolds. They require dependency review, implementation work, and platform build / runtime testing before they should be used beyond demonstration.
- The GitHub push panel asks the person using the app to paste a personal access token and makes requests directly from browser JavaScript. Do not enter a broad-scope or long-lived token into a public or untrusted deployment. A production version should use a safer authorization design or a secure server-side integration.

## Suggested future improvements

1. Add a secure backend or proxy for authenticated AI analysis and code generation.
2. Replace the browser-entered GitHub token flow with a least-privilege GitHub App / OAuth design.
3. Expand and test the rule engine against representative public sample projects.
4. Add automated tests for ZIP parsing, framework detection, compatibility rules, and starter project generation.
5. Validate generated projects with install, build, and runtime tests on target platforms.
