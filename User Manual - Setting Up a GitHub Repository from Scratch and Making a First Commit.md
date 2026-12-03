# Part A: User Manual Procedure
**Task:** Setting Up a GitHub Repository from Scratch and Making a First Commit

## Overview
Git is a tool that tracks changes to your code over time, and GitHub is a website that stores your projects online so you can back them up and share them. In this guide, you will create an online storage space (called a **repository**) and upload your first file to it (called a **commit**).

## Prerequisites
Before you begin, make sure you have the following ready:
* **A computer** running Windows, macOS, or Linux.
* **A free GitHub account** (signed up and logged in at [github.com](https://github.com)).
* **Git installed** on your computer (with your name and email already configured).
* **Access to a command-line terminal** (Git Bash or Command Prompt on Windows; Terminal on macOS or Linux).
* **An active internet connection** to connect to GitHub.

## Step-by-Step Procedure

1. **Create a new repository on GitHub by clicking the `+` icon in the top-right corner of the GitHub website and selecting `New repository`.**
   * *Expected Result:* The "Create a new repository" page loads with a form asking for a repository name and settings.

2. **Type `hello-github` into the "Repository name" field, leave all other checkboxes unselected, and click the green `Create repository` button at the bottom.**
   * *Expected Result:* GitHub creates the empty repository and opens a "Quick setup" page displaying a unique HTTPS URL ending in `.git` (for example, `https://github.com`).

    <img width="1261" height="521" alt="Capture" src="https://github.com/user-attachments/assets/366eded2-c8b7-465d-a08a-ddf11ad3503f" />

3. **Open your command-line terminal on your computer.**
   * *Expected Result:* A terminal window opens displaying a blinking cursor next to your current folder path.

4. **Create a new local folder and move into it by typing `mkdir hello-github && cd hello-github` and pressing Enter.**
   * *Expected Result:* The terminal creates a folder named `hello-github` on your computer and updates your prompt to show that you are inside that folder.

5. **Initialize Git in this folder by typing `git init` and pressing Enter.**
   * *Expected Result:* The terminal prints a confirmation message stating `Initialized empty Git repository in .../hello-github/.git/`.

6. **Create a sample README file by typing `echo "# Hello GitHub" > README.md` and pressing Enter.**
   * *Expected Result:* A new file named `README.md` containing the text `# Hello GitHub` is created inside your folder, and the terminal returns to a clean prompt.

7. **Stage your new file for saving by typing `git add README.md` and pressing Enter.**
   * *Expected Result:* Git prepares `README.md` to be included in your next snapshot (commit) without displaying any error messages.

8. **Save your first commit by typing `git commit -m "Initial commit"` and pressing Enter.**
   * *Expected Result:* The terminal confirms the snapshot was saved locally, displaying a message like `[main (root-commit) a1b2c3d] Initial commit` and `1 file changed, 1 insertion(+)`.

9. **Link your local folder to your online GitHub repository by typing `git remote add origin <YOUR-REPOSITORY-URL>` (replacing `<YOUR-REPOSITORY-URL>` with the URL from Step 2) and pressing Enter.**
   * *Expected Result:* Your local Git repository is now connected to your online GitHub repository under the nickname `origin`, returning to a clean prompt.

10. **Upload your commit to GitHub by typing `git push -u origin main` and pressing Enter.**
    * *Expected Result:* After prompting you to sign in if needed, the terminal displays upload progress ending with `* [new branch] main -> main`. Refreshing your repository page on GitHub now shows your `README.md` file online.

## Troubleshooting Note
* **Common Error:** `error: src refspec main does not match any` (or `git branch` defaults to `master` instead of `main`) when running Step 10.
* **Why it happens:** Older installations of Git name the default starting branch `master`, while GitHub expects `main`. If the names do not match, Git cannot find a branch named `main` to upload.
* **How to fix it:** Rename your local branch to `main` by running `git branch -M main`, and then run `git push -u origin main` again.
