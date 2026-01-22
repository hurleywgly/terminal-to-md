# Terminal → Markdown

A developer-focused web tool that converts terminal output into clean, formatted Markdown code blocks.

🔗 **Live Tool**: [tools.ryanwigley.com/terminal-to-md](https://tools.ryanwigley.com/terminal-to-md)

## What It Does

Formatting terminal logs for GitHub issues or documentation is often tedious. This tool automates the process by:

* Wrapping output in fenced code blocks (` ``` `)
* Preserving or stripping ANSI color codes
* Automatically detecting language syntax (JSON, Python, etc.)
* Generating downloadable `.md` files

## Features

* **GitHub ANSI Support**: Option to keep color codes using the ` ```ansi ` block (supported by GitHub and VS Code).
* **Smart Cleaning**: Removes "backspace" control characters (`\b`) to fix typos that appear in raw logs.
* **Download Mode**: Export your log directly as a `.md` file.
* **Dev Theme**: Styled with the GitHub Dark Dimmed color palette.
* **Privacy First**: All processing happens locally in your browser.

## Usage

1. Paste your terminal output into the input pane.
2. Toggle **Keep Colors** if you want to preserve red/green ANSI codes for GitHub.
3. Click **Copy Markdown** or **Download** to save the file.

## Tech Stack

Single HTML file with:

* Vanilla JavaScript
* Vanilla CSS (Flexbox/Grid)
* No frameworks, no build steps

## Inspired By

[Simon Willison's](https://tools.simonwillison.net/) philosophy of building simple, single-file tools that solve one specific problem well.

---

Built by [Ryan Wigley](https://x.com/rywigs)
