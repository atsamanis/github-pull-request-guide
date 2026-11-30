# How to open a pull request on GitHub (Windows, VS Code)

Propose a change to a file so that someone can review it before it becomes part of the main version of the project. Adding a change to the main version is called merging. By the end of this guide, you will have a pull request open on GitHub. About 15 minutes.

## Before you start

Set up these four things first. Each one says how to check it.

1. **A GitHub account.** Open github.com. You should be signed in.

2. **VS Code, with your repository folder open.** In VS Code, choose **File → Open Folder** and select your repository folder.

3. **The terminal.** In VS Code, press `` Ctrl+` `` to open the terminal. This is where you type commands.

4. **Git for Windows.** In the terminal, run:

   ```powershell
   git --version
   ```

   Git prints a version number, for example `git version 2.56.1.windows.1`. Your number will be different.

### Check your repository

Your repository needs to be connected to GitHub. You also need to be on the `main` branch, with no changes waiting.

1. In the terminal, run:

   ```powershell
   git status
   ```

   You should see:

   ```text
   On branch main
   Your branch is up to date with 'origin/main'.

   nothing to commit, working tree clean
   ```

   - `On branch main` means you are on the `main` branch. If it shows another name, run `git switch main`.
   - `Your branch is up to date with 'origin/main'` means your repository is connected to GitHub.
   - If that line is missing, run `git remote -v`. You should see a web address that starts with `https://github.com/`. If nothing is printed, your repository is not connected to GitHub yet.

> **Note:** The examples in this guide use a file called `practice.md` and a branch called `improve-recipe-notes`. Use the names from your own repository.

### Not covered in this guide

This guide does not explain these topics. GitHub Docs does:

- **Copying a repository from GitHub to your computer:** [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
- **Merging a pull request:** [Merging a pull request](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)

## Steps

### 1. Create a branch

A branch is a separate line of work. It keeps your change apart from the main version of the project, called `main`, so a reviewer can look at it first.

**Note:** Replace `improve-recipe-notes` with a short name for your change. Use lowercase letters and hyphens, with no spaces.

1. In the terminal, run:

   ```powershell
   git switch -c improve-recipe-notes
   ```

   Git prints: `Switched to a new branch 'improve-recipe-notes'`.

### 2. Edit a file

Change the file you want to propose an update to. Git only sees changes that have been saved.

1. In the Explorer panel on the left, click the file you want to change. It opens in the editor.

2. Change some of the text in the file.

   A white dot appears on the file's tab in place of the X. It means the file has unsaved changes.

3. Press `Ctrl+S` to save.

   The white dot disappears.

### 3. Check your change

Before you record your change in Git, check exactly what changed.

1. In the terminal, run:

   ```powershell
   git status
   ```

   Git lists your file under `Changes not staged for commit`, with `modified:` in front of its name. This means Git can see your change but has not recorded it yet.

2. In the terminal, run:

   ```powershell
   git diff
   ```

   Git shows each change. Lines that start with `-` were removed. Lines that start with `+` were added. For example:

   ```text
   -# How to make a carbonara
   +# How to make carbonara
   ```

   Your output will show your own changes.

3. If the bottom of the terminal shows `:` instead of a prompt, press `q` to return to the prompt.

### 4. Stage your change

Staging tells Git which changes to include in your next commit, which is a saved version of your work.

1. In the terminal, run:

   ```powershell
   git add practice.md
   ```

   Replace `practice.md` with the name of the file you changed. Type the name exactly as it appears in the Explorer panel, including capital letters.

   Git prints nothing, so you cannot tell yet whether it worked. Check in the next action.

2. In the terminal, run:

   ```powershell
   git status
   ```

   Your file now appears under `Changes to be committed`. Before, it was under `Changes not staged for commit`.

   If the file is still under `Changes not staged for commit`, check the spelling of the file name and run the `git add` command again.
   
### 5. Commit your change

A commit records your staged change, with a short message that says what you changed.

1. In the terminal, run:

   ```powershell
   git commit -m "Update recipe title and ingredients"
   ```

   Replace the text in quotation marks with a short sentence that describes your change. Start with a verb, for example "Fix", "Add" or "Update".

   Git prints the branch name, a short code for the commit, and a summary:

   ```text
   [improve-recipe-notes de1a399] Update recipe title and ingredients
    1 file changed, 2 insertions(+), 2 deletions(-)
   ```

   Your code and numbers will be different.

2. In the terminal, run:

   ```powershell
   git log --oneline
   ```

   Your commit is the top line. Your branch name appears in parentheses after `HEAD ->`. For example:

   ```text
   de1a399 (HEAD -> improve-recipe-notes) Update recipe title and ingredients
   ```

   Older commits are listed below it.

### 6. Push your branch to GitHub

Your commit is only on your computer until you push it. Pushing uploads your branch to GitHub.

1. In the terminal, run:

   ```powershell
   git push -u origin improve-recipe-notes
   ```

   Replace `improve-recipe-notes` with the name of your branch.

   Git prints several progress lines. Look for these:

   ```text
   remote: Create a pull request for 'improve-recipe-notes' on GitHub by visiting:
   remote:      https://github.com/YOUR-USERNAME/YOUR-REPOSITORY/pull/new/improve-recipe-notes
    * [new branch]      improve-recipe-notes -> improve-recipe-notes
   ```

   Your repository name and link will be different.

2. If a browser window asks you to sign in to GitHub, sign in and approve the request. Then return to the terminal.

### 7. Open the pull request

A pull request asks someone to review your branch before it is merged into `main`.

1. In your repository on GitHub, refresh the page. A yellow banner appears with the name of your branch.

2. Select **Compare & pull request**.

   The page shows `base: main` and `compare:` with your branch name. A green message says **Able to merge**.

3. Check the title. If your branch has one commit, GitHub fills in the title with your commit message. Change it if you want a clearer one.

4. In the description box, write one or two sentences that tell the reviewer what you changed and why. For example: `Updates the recipe title and the first ingredient.`

5. Select **Create pull request**.

### 8. Check that your pull request is open

1. Look at the top of the page. You should see:

   - Your title and the pull request number, for example `#2`
   - A green **Open** label
   - A line that says `wants to merge 1 commit into main from` and your branch name. If you made more than one commit, the number is higher.

2. Select the **Files changed** tab.

   GitHub shows each file you changed. Lines you removed are red and start with `-`. Lines you added are green and start with `+`.

3. Do not select **Merge pull request** yet. A reviewer normally checks your change first.

Your pull request is open. A reviewer can now read your change and leave comments.

## What to do next

- **If you need to change something,** edit the file, then stage, commit and push again to the same branch. Your open pull request updates by itself with the new commit.
- **After a reviewer merges your pull request,** update your computer. In the terminal, run:

  ```powershell
  git switch main
  git pull
  ```

- **To delete the finished branch,** run `git branch -d` followed by your branch name.

## Troubleshooting

### `fatal: The current branch ... has no upstream branch`

You ran `git push` on a branch that has not been uploaded to GitHub before, so Git does not know where to send it.

Git prints:

```text
fatal: The current branch improve-recipe-notes has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin improve-recipe-notes
```

Your branch name will be different.

To fix it, run the command Git suggests, with your own branch name:

```powershell
git push --set-upstream origin improve-recipe-notes
```

Step 6 avoids this error by using `-u`, which does the same thing.