---
title: Open Markdown in Browser
description: Render Markdown documents in your default web browser
---

Render the active or selected Markdown file as a complete HTML document and open it in your default web browser.

## Features

* Single command, `Markdown: Open in Browser`, available from five entry points:
  * Editor title bar globe icon
  * Editor context menu (right-click in a `.md` file)
  * Explorer context menu (right-click an `.md` or `.markdown` file)
  * Command palette
  * Keyboard shortcut: `Ctrl+Shift+Alt+V` (Windows/Linux) or `Cmd+Shift+Alt+V` (macOS)
* Renders Markdown with [`markdown-it`](https://github.com/markdown-it/markdown-it) using safe defaults (raw HTML disabled).
* Styles output with [github-markdown-css](https://github.com/sindresorhus/github-markdown-css).
* Resolves relative image and link URLs against the source file's directory.
* Opens the rendered HTML in the system default browser via `vscode.env.openExternal`.
* Shows a table of contents for documents with at least four H1-H4 headings.
  On viewports below 1544 CSS pixels, expand the Table of Contents control above the article.
  Wider viewports show the contents in a fixed sidebar.

## Usage

1. Open a Markdown file in VS Code.
2. Click the globe icon in the editor title bar, or use any other entry point listed above.
3. The rendered HTML opens in your default web browser.

Dirty buffers are saved automatically before rendering.

## Settings

This extension does not contribute settings yet.

## Known Limitations

* Links to raw workspace HTML and JavaScript files are blocked. SVG images remain available, but standalone SVG documents cannot run scripts.
* Dotfiles, dependency directories, and unsupported file types are not served by the preview server.
* Some browsers restrict cross-directory loads from `file://` URLs. Images outside the Markdown file's directory may not load when the rendered HTML lives in extension storage.
* The extension does not run in virtual workspaces because it depends on Node `fs` to read the source file.
* In untrusted workspaces, the extension still renders Markdown but raw HTML in the source remains disabled.

## Requirements

* VS Code 1.146.0 or later (runtime)
* Node.js 22.13.0 or later (development workflows: `npm install`, `npm run lint`, `npm test`, `npm run package`)

## Dependency security

`npm audit` checks installed package versions, not libraries embedded inside browser bundles.
Mermaid 12.4.1 embeds DOMPurify 3.4.17 even though its installed dependency resolves to 3.5.1.
The embedded version has [template-sanitization advisories](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j).
These require a client-side template engine to evaluate sanitized expressions; this preview does not use one.
Recheck the embedded sanitizer when upgrading Mermaid.

## Release Notes

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This is a personal, independent project and is not affiliated with or endorsed by Microsoft.  
All code and opinions are my own.

