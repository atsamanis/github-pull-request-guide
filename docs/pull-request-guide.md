# How to open a pull request on GitHub (Windows, VS Code)

Propose a change to a file so that someone can review it before it is merged. About 15 minutes.

## Before you start

You need:

- Git for Windows installed. To check, run `git --version`.
- A GitHub account, and you are signed in.
- A repository on your computer that is connected to a repository on GitHub.
- VS Code, with the repository folder open.
- The VS Code terminal open in the repository folder.
- The `main` branch selected, with no unsaved changes.

## Steps

### 1. Create a branch

A branch keeps your change separate from the main version, so a reviewer can look at it first.

Note: Replace `improve-recipe-notes` with a short name for your change. Use lowercase letters and hyphens, with no spaces.

1. In the terminal, run:

   ```powershell
   git switch -c improve-recipe-notes
   ```

   Git prints: `Switched to a new branch 'improve-recipe-notes'`.

### 2. Edit a file

Change the file you want to propose an update to.

1. In the Explorer panel on the left, click the file you want to change. It opens in the editor.
2. Edit the text.

   A white dot appears on the file's tab next to the name, where X was. It means the file has unsaved changes.

3. Press `Ctrl+S` to save. Git only sees changes that have been saved.

   The white dot disappears.