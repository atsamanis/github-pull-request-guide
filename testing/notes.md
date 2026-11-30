# Test notes

## Test 1: author's cold test

**Date:** 30/11/2026
**Tester:** the author (who wrote the guide, so not an independent reader)
**Environment:** Windows 11, VS Code 1.148.0, Git 2.56.1.windows.1
**Method:** I created a new private repository on GitHub with a README file, cloned it, and followed the guide from the top, doing only what the text said. I did not use my memory of writing it. I did not fix anything during the test. I wrote down each point where I hesitated, had to guess, or saw something different.

### Results

Steps 1, 2, 3, 5, 6, 7 and 8 worked as written. Four problems were found and fixed.

| # | Finding | Fix |
|---|---|---|
| 1 | "Before you start" did not say where to run `git --version`. | The prerequisites are now four numbered items. The terminal is explained before the Git check. |
| 2 | The guide did not show how to check that the repository is connected to GitHub. | A new "Check your repository" section uses `git status`, with `git remote -v` as a second check. |
| 3 | The list of prerequisites was not in the order a reader needs them. | The list was reordered: account, VS Code, terminal, Git, then the repository. |
| 4 | Step 4 said that Git printing nothing meant the command worked. In the test, I typed the file name in lowercase, and nothing was printed, but the file was not staged. | Step 4 now tells the reader to type the file name exactly as shown and to check with `git status`. |

### Observations that did not change the guide

- A short `git diff` printed straight back to the prompt, with no `:` at the bottom. In an earlier run, the `:` appeared. The guide's instruction already says "If the bottom of the terminal shows `:`", so it is correct for both cases.
- The browser sign-in at the push step did not appear, because I was already signed in. The guide says "If a browser window asks you to sign in", so the wording is accurate, but I could not test the sign-in itself.

### Limits of this test

- One tester, who is also the author.
- One computer, already signed in to GitHub.
- It did not measure how long the guide takes.

## Planned

- A technical review by someone who uses Git daily.
- A read-through by someone who has never used Git.
- A timed run by a reader who has Git installed but has never opened a pull request, to replace the placeholder time estimate in the guide.