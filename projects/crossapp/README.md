# CrossApp v2.3 — Secure Source-Based Migration Analyzer

**Author:** Devansh Rawat  
**Project type:** Academic / portfolio prototype  
**Implementation:** Single-file HTML, CSS, and Vanilla JavaScript  
**Dependency:** JSZip 3.10.1, pinned to cdnjs with Subresource Integrity (SRI)

CrossApp is a browser-based project inspection tool for planning migrations between web and mobile application frameworks. The v2.3 build replaces the earlier unauthenticated AI / GitHub integrations and fixed fallback report with a transparent, local, rule-based source analyzer.

## Try the live demo

Open the [CrossApp v2.3 demo](CrossApp_v2.3_Secure.html) in a modern browser. Select **Load demo ZIP**, choose **Web → Mobile** or **Mobile → Web**, and click **Analyze project ZIP**. You can then inspect framework detection, migration findings, category scores, recommended next steps, and export options.

You can also upload a ZIP of your own project. The archive limit is 20 MB.

## What v2.3 does

- Reads ZIP archives locally in the browser and previews safe file paths.
- Enforces limits of 20 MB per archive, 1,200 archive entries, 1 MB per inspected source file, 4 MB of source text, and 35 inspected text files.
- Skips common dependency, build, and generated folders such as `node_modules`, `.git`, `.expo`, `dist`, and `build`.
- Detects common framework signals from manifests and source files, including React, Vue, Angular, React Native, Expo, Ionic, and Flutter (depending on selected direction).
- Scans for platform-specific patterns such as DOM APIs, browser routing, browser storage, web styling, native device modules, React Navigation, React Native primitives, and native storage.
- Produces file-path evidence, migration findings, category scores, a rule-based compatibility indicator, and recommendations.
- Exports a JSON report and a print-friendly report.
- Builds a starter ZIP with a basic target scaffold, migration TODOs, inspected file names, and the report.
- Includes an in-browser sample project ZIP so the workflow is easy to demonstrate.

## Security and privacy changes

- Removed browser-side Anthropic API requests and API-key handling.
- Removed the GitHub personal-access-token form and direct GitHub Contents API writes.
- Source files are not posted to an application backend or external AI endpoint; analysis is performed in the browser.
- Uses a restrictive Content Security Policy with a SHA-256 hash for the inline application script and `connect-src 'none'` for application network connections.
- Loads the pinned JSZip 3.10.1 CDN resource with SRI and anonymous CORS.
- Validates ZIP paths, rejects unsafe paths and control characters, skips oversized source files, and caps inspected file count and aggregate source text.
- Renders ZIP-derived filenames and report content as text or HTML-escaped values instead of inserting raw source strings into markup.
- Does not persist source code or report history in local storage.

The browser still downloads the pinned JSZip library from cdnjs; uploaded archive contents are not sent to that CDN. This remains a client-side portfolio demo, not a security-audited production service.

## What the score means

The compatibility indicator is a heuristic derived from recognized source patterns and category deductions. It is not a successful build, runtime compatibility test, AI judgement, or guarantee of migration effort. A lack of detected patterns does not prove that the project is compatible. Findings depend on the files included within the configured scan limits.

## What the generated ZIP means

The generated ZIP is a fresh starter scaffold for React Native + Expo or React + Vite. It does not automatically translate the uploaded application, copy its proprietary source files, recreate its screens, or preserve its business logic. The `MIGRATION-TODO.md` and JSON report identify work to complete manually.

## Validation status

- JavaScript syntax validation with Node.js: **passed** (`node --check`).
- Static review of browser-side network calls, credential inputs, untrusted HTML insertion, archive limits, and exported report handling: **completed**.
- Automated browser end-to-end test: **not completed** in the build environment because its headless Chromium process did not start reliably. Test with the included sample ZIP in a normal desktop browser before presenting the demo.

## Historical source

The previous v2.2 source is retained in the repository as [CrossApp_Source.html.txt](CrossApp_Source.html.txt). That historical build contains the incomplete AI authentication, browser-side GitHub token handling, fixed fallback report, and dynamic HTML-rendering limitations described in the earlier project documentation. The v2.3 secure demo is the recommended version to present.

## Technology

HTML5 · CSS3 · Vanilla JavaScript · JSZip · File API · Blob / URL APIs · browser Print API
