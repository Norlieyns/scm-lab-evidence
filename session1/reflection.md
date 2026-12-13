Session 1 Reflection

Name: SITI NORLIE YANA
Student ID: 101059
Method: All Git operations in this session were done using the Git command line (Git Bash / Terminal).

Repositories

GitHub Skills exercise repository: https://github.com/Norlieyns/skills-introduction-to-github.git
Evidence repository: https://github.com/Norlieyns/scm-lab-evidence.git

Q1. Why is a commit history useful when maintaining software?
A commit history records every change made to the project, along with who made it, when it was made, and why. When a bug is reported, a maintainer can go back through the history to locate the commit that introduced it, then read the diff to understand the cause rather than guessing. In my own repository, for instance, the commit "Add student name to README" changed only README.md, so if README.md had suddenly broken, I would know exactly which change to inspect or undo. Clear commit messages like "Add .gitignore" and "Add Session 1 notes" also allow a new maintainer to understand how the project evolved without having to ask the original author

Q2. Difference between Git and GitHub
Git is the version control program installed on my computer; it tracks changes, creates commits and branches, and functions even without an internet connection. GitHub is an online service that hosts Git repositories and provides collaboration features like pull requests and issues. My scm-lab-evidence repository started out as a Git-only folder on my laptop and only became visible on GitHub after I added a remote and ran git push. The GitHub Skills exercise repository was created straight on GitHub, and I worked on it in the browser using GitHub's pull request feature, which Git by itself does not offer.

Q3. Why use a branch and pull request instead of changing main directly?
Doing your work on a branch keeps incomplete or untested changes out of main, which should always contain a stable, working version. A pull request allows another person to review the changes (and automated checks to run) before they get merged. This lowers the chance of breaking main with a mistake, and makes it simple to throw away a bad change just by not merging it.

Q4. Which commands changed only my computer, and which changed GitHub?

Only my computer (local): git init, git status, git add, git commit, git diff, git log, git switch -c, git switch, git merge, git branch -d, git restore, git remote add origin (it only saves the remote's address locally), and git config.

Changed GitHub (or fetched from it): git push -u origin main and git push upload my commits to GitHub, which changed the remote repository. git clone and git pull only download from GitHub, so they change my computer, not GitHub. Creating the repository and doing the exercise's pull request and merge in the browser also changed GitHub directly.

Concept table (corrected after comparing with Appendix A)

| Term | Definition |
|---|---|
| Repository | A project folder along with its complete history of changes. |
| Working tree (working directory) | The files on my computer that I can see and edit. |
| Staging area (index) | The list of changes I have selected to include in the next commit. |
| Commit | A saved snapshot of the staged changes, including a message, author and date. |
| Branch | A movable pointer to a line of commits, used for working in parallel. |
| Merge | Combining the work of two branches into a single one. |
| Remote | A copy of the repository on a different server, such as origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads and integrates new commits from the remote; clone makes a first copy of a remote repository. |