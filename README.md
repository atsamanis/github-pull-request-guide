# How to open a pull request on GitHub (Windows, VS Code)

A short how-to guide for beginners. Independent writing sample. Not affiliated with GitHub.

**Status:** Draft. Tested once by the author in a clean repository (Windows 11 Pro, VS Code 1.148.0, Git 2.56.1, November 2026). Not yet tested by outside readers.

## Read the guide

[docs/pull-request-guide.md](docs/pull-request-guide.md)

## What this is

A step-by-step guide to proposing a change to a Markdown file with a pull request, using VS Code and the terminal on Windows. It has 8 steps, a troubleshooting section, and links to GitHub Docs for topics it leaves out.

## Who it is for

Someone who has Git installed and a GitHub account, and has never opened a pull request.

## How it was made

- Every step was performed on a real repository. The expected results come from the actual screen output.
- The finished guide was then followed from scratch in a new repository. That test found four problems, which were fixed: where to run `git --version`, how to check the repository connection, the order of the prerequisites, and a wrong claim in step 4.
- All changes went through branches and pull requests, so the history shows the process.

## Structure

- `docs/pull-request-guide.md`: the guide
- `planning/scope.md`: audience, scope and decisions
- `testing/notes.md`: test notes

## Limitations

- Tested by the author, and not yet by outside readers.
- Windows and VS Code only.
- Based on the GitHub interface as of November 2026. Screens may change.
- The time estimate in the guide (about 15 minutes) is the author's estimate and has not been timed with outside readers.