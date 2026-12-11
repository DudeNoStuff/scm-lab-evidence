# Session 1 Reflection

## Reflection Questions

### Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.
A commit history keeps a clear record of every change made to a project, showing what was updated, who did it, and when it happened. When maintaining software, this helps me trace back through past versions to find the exact commit that broke something instead of checking every file manually. For example, in my `scm-lab-evidence` repository, if an unwanted log file got tracked or my student details were missing, I could check commits `6f2634c` ("Add .gitignore") or `1dc8e3a` ("Add README student name to README") to see when those updates were saved. Having clear commit messages makes it much easier to understand why a change was made and fix mistakes safely.

### Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and `scm-lab-evidence`) as examples.
Git is the version control tool installed directly on my computer that tracks file changes, manages branches, and saves my commit history offline. GitHub is an online platform that hosts Git repositories in the cloud and adds teamwork tools like pull requests and automated checks. In this lab, I used Git on my laptop to initialize `scm-lab-evidence`, make local commits, and merge `session1-notes` before going online. Then I used GitHub to host `skills-introduction-to-github` and `scm-lab-evidence`, where the exercise bot checked my work and my teammate clone could pull and push updates.

### Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing `main` directly. What risk does this reduce?
Working on `my-first-branch` and opening pull request `#2` instead of editing `main` directly reduces the risk of breaking the working version of the project with unfinished or buggy code. Keeping new changes on a separate branch ensures that `main` stays clean and stable while I am still testing my edits. Opening a pull request also gives automated checks and other team members a chance to review the changes before they get merged into `main`.

### Q4. State which of your commands changed only your computer and which changed GitHub.
Commands like `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, and `git restore` only changed the files and repository history on my local computer. `git clone` and `git pull` also only updated my local machine by copying commits down from GitHub into my local folders (`scm-lab-evidence-teammate` and `scm-lab-evidence`). The only command that actually changed GitHub was `git push` (and `git push -u origin main`), which uploaded my local commits to my remote repository.

---

## Concept Table (Part 1)

| Term | Definition |
| :--- | :--- |
| **Repository** | The project folder together with its hidden `.git` folder containing the full history of changes. |
| **Working tree (working directory)** | The actual project files and folders on my computer that I currently see and edit. |
| **Staging area (index)** | The holding list where I select and prepare modified files before saving them into the next commit. |
| **Commit** | A saved snapshot of staged changes stored in history with a unique ID, author, date, and message. |
| **Branch** | A movable pointer to a line of commits that lets me work on features separately from other branches. |
| **Merge** | The process of combining changes from one branch into another branch. |
| **Remote** | A copy of the repository stored on another server, such as `origin` on GitHub. |
| **Push / Pull / Clone** | `Push` uploads local commits to a remote, `pull` downloads and merges remote commits into my local branch, and `clone` copies a remote repository onto my computer for the first time. |
