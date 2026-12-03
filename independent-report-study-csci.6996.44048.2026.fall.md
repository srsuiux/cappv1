# cappv1: Independent Study Report

[![CI](https://github.com/srsuiux/cappv1/actions/workflows/ci.yml/badge.svg)](https://github.com/srsuiux/cappv1/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![Mac and Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey)

CSCI 6996 (44048), Fall 2026 · Sundar Raj · December 3, 2026

## Summary

cappv1 is a free, open-source tool I built that writes alt text and fixes accessibility structure in PowerPoint (.pptx) and Word (.docx) course files, so they pass Blackboard Ally. It reached version 1.8.0 on 4 November 2026 after 163 commits and 13 releases.

| | |
| --- | --- |
| What it does | Describes pictures, tables, charts, SmartArt and embedded objects with a vision AI model, and writes that text where PowerPoint and Word keep alt text |
| Who it is for | Instructors and TAs preparing course files for Blackboard |
| Install | `pipx install cappv1` |
| Package | [pypi.org/project/cappv1](https://pypi.org/project/cappv1/) |
| Source code | [github.com/srsuiux/cappv1](https://github.com/srsuiux/cappv1/tree/main) |
| License | MIT (open source) |
| Runs on | macOS and Linux (Windows through WSL), Python 3.11 or newer |
| Status | In daily use for my own TA work |

## Background: where it started

Dr. Angello asked me to fix the accessibility issues Blackboard Ally reported on course documents, PDFs and PowerPoint files. Fixing them by hand meant opening every file, writing a description for each picture and table, and checking headings and contrast one item at a time.

That took far too long to repeat across a whole course. As a TA, I wanted to turn that time into something reusable. AI tools can now help write both the code and the descriptions, so I decided to build a tool anyone could use, including other instructors on campus.

This tool was not part of my TA duties. I took it on as independent study, working on it for roughly 1 to 2 hours a week, and sometimes more.

## Goals and design principles

The main rule: a fixed file must look exactly like the original. An instructor should be able to run the tool and upload the result without checking every slide again.

1. **Nothing visible changes.** The tool writes alt text into the same field that PowerPoint's and Word's own "Edit Alt Text" panel uses. Layout, fonts, colors, images and text stay the same. Other fixes come from a short, named list, and each must be invisible. One visible exception was approved: Word text that fails the 4.5:1 contrast check is darkened, and every change is noted.
2. **Privacy.** Only the picture or table being described, plus nearby slide text, goes to the AI service. Files can also be processed completely on the computer with a local model (Ollama). There is no tracking, analytics or cookies.
3. **Choice of AI service.** OpenRouter (including free models), OpenAI, Anthropic or local Ollama.
4. **Easy to use.** One install command. A guided terminal session and a browser interface. Plain-language messages that say what went wrong and what to do next.
5. **Open source.** MIT-licensed, public on GitHub, published on PyPI.

## Approach

I worked in short weekly cycles: run the tool on real course files, check the results in PowerPoint, Word and Blackboard Ally, then fix what failed. Each fix came with an automated test so it could not break again.

- **Start small.** The first version (3 September 2026) only described pictures in PowerPoint, from the terminal. Tables, charts, SmartArt, embedded objects, Word files and the web interface came later, one at a time.
- **AI-assisted development.** I used an AI coding assistant to write much of the code. A written rules file (`docs/scope.md`) and a workflow guide kept every change within the rules: nothing visible changes, privacy is kept, and every change needs a test.
- **Layered design.** The terminal and the browser call the same services, so they always agree. Only the engine reads and writes files.
- **Version control.** Each change is made on its own branch, reviewed in a pull request and merged into `main`. Each release is tagged and listed in the changelog.

Architecture: both interfaces share one service layer; only the engine touches files.

```
 ┌──────────────────────────┐   ┌──────────────────────────┐
 │     Terminal session     │   │      Web interface       │
 │ slash commands, run view │   │ local only, with a token │
 └────────────┬─────────────┘   └────────────┬─────────────┘
              ▼                              ▼
 ┌──────────────────────────────────────────────────────────┐
 │                         Services                         │
 │      settings, models, files, runs, health, storage      │
 └────────────────────────────┬─────────────────────────────┘
                              ▼
 ┌──────────────────────────────────────────────────────────┐      ┌─────────────────────┐
 │                          Engine                          │ ◀──▶ │     AI service      │
 │    PowerPoint and Word readers, pipeline, AI client      │      │ OpenRouter, OpenAI, │
 │        writes only alt text and the listed fixes         │      │ Anthropic or Ollama │
 └──────────────▲───────────────────────────┬───────────────┘      └─────────────────────┘
          reads │                           │ writes                 gets one item and
 ┌──────────────┴───────────┐   ┌───────────▼──────────────┐         nearby text, returns
 │ Your file (.pptx/.docx)  │   │      Finished copy       │         the alt text
 │      never modified      │   │ kept in a dated folder   │
 └──────────────────────────┘   └──────────────────────────┘
```

The person's original file is only read. Each AI request includes one picture or table and the text near it, never the whole file.

## Experiments and what I learned

Most features came from testing on real course files and following up on failures. Each row below is a problem I found, what I tried, and what is in the tool now.

| Problem found | What I tried and learned | Result in the tool |
| --- | --- | --- |
| Pictures on 2 of 45 slides got no alt text | The python-pptx library reports pictures placed through a layout placeholder as "placeholder", not "picture" | Shapes are matched by their XML tag. A second count of pictures stops the run if any are missed |
| Embedded Word and Visio objects had no description | Their preview images (WMF/EMF) were rejected by every vision model tried (Anthropic, Google, Amazon, Azure) | Text is read from inside the object instead. Even noisy text gave accurate descriptions when the prompt says to ignore noise |
| SmartArt diagrams were skipped | python-pptx has no SmartArt support at all | The diagram's own data file is read as an outline, so the model can describe relationships |
| Ally still reported "tables are missing headers" | A Word test file scored 68% with the Header Row box alone and 100% with Repeat Header Row as well | Both are written. In decks, the header flag is written only when it changes nothing you can see |
| Finished files showed a repair prompt and would not preview in Blackboard | Re-saving through python-pptx and python-docx dropped some internal links | Output is now the original file with only the changed slides or the document body replaced |
| Word would not open some files with table descriptions | Files saved by LibreOffice or older Word (compatibility mode 11/12) cannot hold them | Table descriptions are skipped in that mode, and a note says to use Save As in Word first |
| Old .doc files | LibreOffice converts them well but is a large install; macOS textutil silently dropped pictures | Not supported. Users save as .docx in Word first |
| Two similar plain-color pictures shared one description | Pictures were being matched by a visual fingerprint | Pictures are matched by their exact bytes |
| A damaged object stopped the whole file | One missing internal part raised an error | That item is skipped with a note, and the rest of the file is finished |
| A paid API key returned "payment required" errors | Billing and login errors were being retried | The default is a free OpenRouter model, and billing or login errors stop the run right away with a clear message |

## Release history

The tool went from a picture-only script to a published package in about two months. Newest first, from the GitHub commit log and [changelog](https://github.com/srsuiux/cappv1/blob/main/CHANGELOG.md).

| Date (2026) | Version | What changed |
| --- | --- | --- |
| 4 Nov | 1.8.0 | Choose short, standard or long alt text; libraries updated |
| 30 Oct | 1.7.0 / 1.7.1 | Published on PyPI (`pipx install cappv1`); run history; Appearance and Changelog pages; full CI checks; PowerPoint output no longer triggers a repair prompt |
| 29 Oct | 1.6.0 | Word: Blackboard Ally structure fixes and self-check, embedded objects, table headers; damaged items skipped instead of stopping the file |
| 29 Oct | 1.5.0 | Word (.docx) support: alt text for pictures and tables |
| 27 Oct | 1.4.0 to 1.4.3 | Read-only accessibility report: low contrast and reading order |
| 27 Oct | 1.3.0 | Table header rows marked when nothing changes visually |
| 27 Oct | 1.2.0 | Local web interface, HTTP API and service layer with automated tests |
| 26 Oct | 1.1.0 | MIT license; interactive terminal session; local Ollama; existing alt text kept; crash-safe runs |
| 26 Oct | 1.0.0 | First tagged engine: OpenRouter, OpenAI, Anthropic and Ollama |
| 9 Sep | (no tag) | Tables, charts, SmartArt, embedded objects and decorative shapes; placeholder picture bug fixed |
| 3 Sep | (no tag) | First commit: alt text for PowerPoint pictures from the terminal |

## Features supported today (v1.8.0)

PowerPoint and Word files are fully supported. PDFs are not supported yet; see Limitations below.

| Area | PowerPoint (.pptx) | Word (.docx) |
| --- | --- | --- |
| Picture alt text | Yes, using the slide's title, body and notes as context | Yes, using the nearest heading and nearby paragraphs |
| Table alt text | Yes | Yes, except in old compatibility-mode files |
| Chart alt text | Yes, from the chart's data | Not yet |
| SmartArt alt text | Yes | Not yet |
| Embedded objects (Word, Excel, Visio) | Yes | Yes |
| Decorative marking | Tiny or invisible shapes | Tiny pictures, or pictures the model marks decorative |
| Table header row | Yes, only when nothing changes visually | Yes, on every table |
| Blackboard Ally structure fixes | Not applicable | Heading levels renumbered, document title filled in, low-contrast text darkened |
| Accessibility report (read only) | Low contrast and reading order | Self-check against the Ally rules |

Across both file types:

- **Keeps existing alt text.** Text the author already wrote is kept or improved, not replaced.
- **Alt text length.** Short, standard or long.
- **Crash-safe and resumable.** Progress is saved, so a stopped run picks up where it left off.
- **Run history.** Each run's finished copies are kept in a dated folder until you delete them.
- **Two interfaces.** A terminal session with slash commands, and a local web interface with Files, Services, Health, Accessibility, Privacy and Appearance pages.
- **Accessible interface.** Light and dark themes with tested 4.5:1 contrast, keyboard and screen-reader support, and buttons at least 44 px.

## Screenshots

These are the same screenshots used in the project README.

<img src="docs/images/web-overview.png" alt="The cappv1 Overview page in dark theme: a status bar showing OpenAI and gpt-4o-mini, a card saying all files are finished, counts of files in the list, finished and waiting, and cards for the AI service, health and your data." width="900">

### Terminal

<img src="docs/images/terminal-welcome.png" alt="Terminal showing the cappv1 welcome box with version 1.6.0, the chosen service OpenAI gpt-4o-mini, a warning that slide content is sent to OpenAI, and the /init command opening the local web page." width="760">

<img src="docs/images/terminal-commands.png" alt="Typing a slash in cappv1 lists the commands with a short description each: run, files, init, models, doctor, audit, web, status, history, remove, open, clean, clear, help and exit." width="760">

<img src="docs/images/terminal-help.png" alt="The /help list in the cappv1 terminal: each slash command with its aliases and a one-line description, and a tip to drag a .pptx or .docx file into the window to add it." width="760">

<img src="docs/images/terminal-web-launch.png" alt="Terminal output after /init: the web page is running on this computer only, with its local address, opened in your browser." width="620">

### Web interface

| **Files.** Add files, tick the ones to run, watch progress, and download or delete finished copies kept per run.<br><img src="docs/images/web-files.png" alt="The Files page with a drop area, Current files, Past files and Finished copies grouped by run with download and delete buttons." width="420"> | **Services.** Choose the AI service and model, and see exactly what each one does with your slides before you pick.<br><img src="docs/images/web-services.png" alt="The Services page listing Ollama, OpenRouter, OpenAI and Anthropic with what each does with slide content, and a panel for the model and API key." width="420"> |
| --- | --- |
| **Health.** One page that checks your settings, key and folders, and says how to fix anything that fails.<br><img src="docs/images/web-health.png" alt="The Health page with five green checks: settings file found, API key set, service accepts the key, Python packages installed, and input and output folders ready." width="420"> | **Your data.** Everything cappv1 keeps, where it is, and one button to erase it.<br><img src="docs/images/web-your-data.png" alt="The Your data page listing what is kept: decks, finished decks, saved progress, run logs and settings, each with its folder, plus an erase panel." width="420"> |

## Availability and how to use it

Anyone can install cappv1 with one command, free, from PyPI. The source code is public on GitHub under the MIT license, so others can use it, change it and contribute.

- **PyPI:** [pypi.org/project/cappv1](https://pypi.org/project/cappv1/), published since v1.7.0. Each version tag on GitHub builds and uploads the release automatically, with no stored password.
- **GitHub:** [github.com/srsuiux/cappv1](https://github.com/srsuiux/cappv1/tree/main), with a README, docs, changelog, contribution guide, security policy and issue templates.

To use it:

1. Install: `pipx install cappv1`
2. Start: `cappv1`, then `/init` to choose an AI service and model. Choose Ollama to keep everything on your computer.
3. Add .pptx or .docx files, from the terminal or the browser (`cappv1 --web`).
4. Run, then download the finished copies. The original files are never changed.

## Testing and quality

The project has 170 automated tests in 18 test files, and they run on every change. I also tested every feature on real course files and use the tool for my TA work every day.

- **Nothing-else-changes tests.** A sample deck and Word files are processed, and the output is compared to the input. Only the alt text and the listed fixes may differ.
- **Interface tests.** The tests check that every color pair keeps 4.5:1 contrast in light and dark mode, that pages load no outside scripts, and that the Privacy page matches what the code really sends.
- **Continuous integration (GitHub Actions).** Lint (ruff), type checks (mypy), tests on Linux and macOS with Python 3.11, 3.12 and 3.13, a package build that is installed and run, and a docs link check.
- **Upkeep.** Dependabot keeps libraries up to date. The release workflow publishes to PyPI.
- **Blackboard Ally.** A Word test file scored 100% in Ally after the fixes. The built-in check confirms the Ally rules in each file's XML; it does not replace a real Ally score.

## Time, learning and next steps

**Time.** About 1 to 2 hours a week, sometimes more, from 3 September to 4 November 2026 (commits on 9 separate days), plus daily use since then.

**What I learned.**

- How accessibility checkers like Blackboard Ally score files, and which WCAG rules matter for course materials (alt text, table headers, heading order, 4.5:1 contrast).
- How PowerPoint and Word files are built inside (Office Open XML), and how to change one field without breaking the rest.
- How to use AI vision models well: writing prompts, handling noisy input, and protecting privacy.
- How to work with AI coding assistants on a real project, with written rules (`docs/scope.md`) that keep the work on track.
- Software practice: layered design, automated tests, continuous integration, version control, versioned releases and packaging on PyPI.

**Limitations and future work.**

- PDF files, which were part of the original request, are not supported yet.
- Word: charts, SmartArt, headers and footers, and EMF/WMF/SVG/TIFF pictures are not handled yet.
- Old .doc files are not supported; save as .docx first.
- Planned: a file health check and a screen-reader audit. The accessibility report has no browser page yet for Word files.
- Not started: Windows without WSL, and a Homebrew install.
- The AI-written alt text should still be reviewed by someone who knows the course content.
