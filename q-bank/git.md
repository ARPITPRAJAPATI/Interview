# Git Interview Preparation

<text></text>

**73 Git Interview Questions & Answers**

*Simple explanations • Practical use cases • Important commands*

---

## Section 1: Git Fundamentals

### Q1. What is a Git Repository?

A Git repository is a project folder tracked by Git. It stores files, commits, branches and the complete change history.

**Use Case:** You create a repository for your banking application to track every code change.

### Q2. What is the `.git` directory?

The `.git` directory is a hidden folder that stores Git's internal information, including commit history, branches, tags and configuration.

**Use Case:** When you run `git init`, Git creates this directory to start tracking your project.

### Q3. Difference between Git and GitHub

| Git | GitHub |
|---|---|
| Version control tool | Online code hosting platform |
| Runs locally | Runs on the internet |
| Tracks code changes | Helps teams collaborate |
| Works offline | Requires internet for remote operations |

**Use Case:** You use Git to commit changes locally and GitHub to share your code with teammates.

### Q4. What is `origin` in Git?

`origin` is the default name generally given to a remote repository when you clone a project. It acts as a shortcut for the remote URL.

**Use Case:** You push your local code to GitHub using:

```bash
git push origin main
```

### Q5. What is the purpose of `.gitignore`?

`.gitignore` tells Git which untracked files and folders should be ignored.

**Use Case:** In a Node.js project, you don't want to upload `node_modules`, `.env` or log files.

**Example:**

```gitignore
node_modules/
.env
*.log
```

### Q6. What is a Version Control System (VCS)?

A Version Control System records changes made to files over time. It helps developers collaborate and restore earlier versions.

**Use Case:** If a new feature breaks your application, you can inspect previous versions and recover working code.

### Q7. What is the Git Workflow?

A common Git workflow consists of these steps:

1. Create or clone a repository.
2. Make changes in the working directory.
3. Stage changes using `git add`.
4. Save changes using `git commit`.
5. Upload commits using `git push`.

**Use Case:** After fixing a bug, you stage the file, commit the fix and push it to GitHub.

### Q8. What does `git push` do?

`git push` uploads your local commits to a remote repository.

**Use Case:** After completing a feature locally, you push it so your teammates can access your changes.

```bash
git push origin main
```

### Q9. What does `git pull` do?

`git pull` downloads changes from a remote repository and integrates them into your current branch. Normally, it performs a fetch followed by a merge.

**Use Case:** Before starting work, you pull the latest team changes to update your local branch.

```bash
git pull origin main
```

### Q10. Difference between Fork and Clone

- **Fork:** Creates your own copy of another repository on a hosting platform like GitHub.
- **Clone:** Downloads a repository to your local computer.

**Use Case:** You fork an open-source project on GitHub and then clone your fork to make changes locally.

### Q11. What does `git clone` do?

`git clone` downloads a repository to your computer, including its files and Git history.

**Use Case:** A new developer clones an existing project from GitHub to start working on it.

```bash
git clone https://github.com/user/project.git
```

### Q12. What are the advantages of Git?

- Tracks code changes.
- Maintains project history.
- Supports branching and merging.
- Allows offline development.
- Makes team collaboration easier.
- Free and open source.

**Use Case:** Multiple developers can work on separate features without directly changing the main branch.

### Q13. Difference between `git init` and `git clone`

- `git init` creates a new Git repository in an existing folder.
- `git clone` downloads an existing repository from another location.

**Use Case:** Use `git init` for a new project and `git clone` when joining an existing project.

### Q14. What is `git add`?

`git add` moves selected changes from the working directory to the staging area.

**Use Case:** You changed `server.js` and want to include it in your next commit.

```bash
git add server.js
```

### Q15. What is `git status`?

`git status` displays the current state of your working directory and staging area.

It tells you which files are:

- Modified
- Staged
- Untracked

**Use Case:** Before committing, you check which files are ready to be committed.

```bash
git status
```

### Q16. What is a Commit in Git?

A commit is a saved snapshot of staged changes. Each commit has a unique ID and a message.

**Use Case:** After fixing a login bug, you create a commit to record that change.

```bash
git commit -m "Fix login validation"
```

### Q17. What does `git log` do?

`git log` displays the commit history of a repository, including commit IDs, authors, dates and messages.

**Use Case:** You want to check which changes were made recently and who made them.

```bash
git log
```

### Q18. What does `git show` do?

`git show` displays information about a particular commit, including the changes made in it.

**Use Case:** You want to inspect exactly what changed in a particular commit.

```bash
git show <commit-hash>
```

### Q19. What does `git restore` do?

`git restore` restores files in the working directory or removes them from the staging area.

**Use Case:** You made unwanted unstaged changes to a file and want to discard them.

```bash
git restore file.txt
```

To unstage a file without losing its edits:

```bash
git restore --staged file.txt
```

### Q20. What does `git clean` do?

`git clean` removes untracked files and directories from the working directory.

**Use Case:** You want to remove temporary files that Git is not tracking.

First preview the files:

```bash
git clean -n
```

Remove untracked files:

```bash
git clean -f
```

---

## Section 2: Git Internals and Repository Management

### Q21. What is a Git Conflict?

A conflict occurs when Git cannot automatically combine changes, often because two branches modify the same part of a file differently.

**Use Case:** Two developers edit the same line in `server.js`. Git asks them to resolve the conflict before completing the merge.

### Q22. What is the Index in Git?

The index is another name for the staging area. It stores the changes selected for the next commit.

**Use Case:** You modify five files but want to commit only two. You stage those two files using `git add`.

### Q23. Explain the Git Lifecycle.

A file generally moves through these stages:

1. **Working Directory:** You create or edit files.
2. **Staging Area:** You select changes using `git add`.
3. **Local Repository:** You save changes using `git commit`.
4. **Remote Repository:** You share commits using `git push`.

**Use Case:** You develop a feature, stage the changes, commit them and push them to GitHub.

### Q24. How do you change the last commit?

Use `git commit --amend` to modify the latest commit message or include additional staged changes in that commit.

**Use Case:** You forgot to include a file or made a typo in the previous commit message.

```bash
git add forgotten-file.js
git commit --amend
```

**Note:** Amending changes the commit ID. Avoid amending commits already shared with teammates unless you understand the impact.

### Q25. What is `git checkout`?

`git checkout` is an older command used to switch branches or restore files.

Modern Git provides two clearer commands:

- `git switch` – For switching branches.
- `git restore` – For restoring files.

**Use Case:** Older tutorials may use `git checkout dev` to switch to the `dev` branch.

### Q26. How do you switch branches in Git?

Use `git switch` to move from one branch to another.

**Use Case:** You move from `main` to `feature-login` to work on a new feature.

```bash
git switch feature-login
```

### Q27. What are the types of Git Repositories?

There are two common types:

**1. Bare Repository**

- Stores Git data and history.
- Does not contain a working directory.
- Commonly used as a shared repository.

**2. Non-Bare Repository**

- Contains Git data and a working directory.
- Developers can edit files and commit changes.

**Use Case:** Developers work in their own non-bare repositories and push changes to a shared bare repository.

Create a bare repository:

```bash
git init --bare shared-project.git
```

### Q28. How does Git handle File Deletion?

Use `git rm` to delete a file and stage its deletion.

Use `git rm --cached` to stop tracking a file while keeping it on your computer.

**Use Case:** You remove an old source file or stop tracking a local configuration file.

```bash
git rm old-file.txt

git rm --cached local-config.json
```

### Q29. How do you create a Git Alias?

A Git alias is a shortcut for a frequently used Git command.

**Use Case:** Instead of typing `git status` repeatedly, you can create a shortcut.

```bash
git config --global alias.st "status"
```

Now you can simply run:

```bash
git st
```

### Q30. Difference between `git fetch` and `git pull`

**git fetch**

- Downloads remote updates.
- Does not merge them into your current branch.
- Lets you inspect changes before integrating them.

**git pull**

- Downloads remote updates.
- Integrates them into your current branch.
- Normally performs fetch followed by merge.

**Use Case:** Use `fetch` when you want to inspect changes first. Use `pull` when you are ready to update your branch.

```bash
git fetch

git pull
```

### Q31. What is Git Rebase?

`git rebase` reapplies your branch's commits on top of another branch's latest commit. It helps maintain a linear commit history.

**Use Case:** Your feature branch is behind `main`. You rebase it onto `main` to include the latest changes.

```bash
git switch feature

git rebase main
```

**Important:** Avoid rebasing shared commits because rebase rewrites commit history.

### Q32. How do you create a Git Repository?

Follow these steps:

1. Create a project folder.
2. Open the terminal inside that folder.
3. Run the following command:

```bash
git init
```

**Use Case:** You have created a new application and want Git to track its changes.

### Q33. Difference between `git remote` and `git clone`

- `git remote` manages connections to remote repositories.
- `git clone` downloads a repository to your computer.

**Use Case:** Use `git clone` to download an existing project. Use `git remote add` to connect an existing local project to GitHub.

```bash
git remote add origin https://github.com/user/project.git

git remote -v
```

### Q34. What are the benefits of a Pull Request?

A Pull Request (PR) is a request to review and merge changes from one branch into another.

**Benefits:**

- Enables code reviews.
- Helps identify bugs.
- Allows discussion and feedback.
- Improves code quality.
- Protects important branches.

**Use Case:** After completing a feature, you open a PR so teammates can review your code before merging it into `main`.

### Q35. What is a Git Bundle?

A Git bundle is a single file containing Git commits and references. It allows repository data to be transferred without a network connection.

**Use Case:** You need to share a repository with a teammate who is offline, so you create a bundle and transfer it using a USB drive.

```bash
git bundle create project.bundle --all
```

Clone from the bundle:

```bash
git clone project.bundle project-copy
```

### Q36. Advantages of Git over SVN

Git is a distributed version control system, while SVN is centralized.

**Advantages of Git:**

- Every developer has a local repository.
- Most operations work offline.
- Branching and merging are efficient.
- Developers can commit locally.
- Collaboration is flexible.

**Use Case:** A developer can commit and inspect project history without an internet connection and push changes later.

---

## Section 3: Branching, Stashing and Undo Operations

### Q37. What is `git stash`?

`git stash` temporarily saves uncommitted changes so you can work on something else without creating a commit.

**Use Case:** You are developing a feature but suddenly need to switch branches to fix an urgent bug.

```bash
git stash

git stash pop
```

- `git stash pop` reapplies changes and removes the stash entry if successful.
- `git stash apply` reapplies changes but keeps the stash entry.

### Q38. How do you revert a commit that has already been pushed?

Use `git revert <commit-hash>`.

It creates a new commit that reverses the changes made by an earlier commit.

**Use Case:** A faulty change has already been pushed to a shared branch. You want to undo it without rewriting shared history.

```bash
git revert <commit-hash>

git push origin main
```

### Q39. Difference between `git revert` and `git reset`

| git revert | git reset |
|---|---|
| Creates a new commit | Moves the current branch reference |
| Preserves existing history | Can change local history |
| Safer for shared branches | Commonly used for local corrections |
| Reverses selected changes | Can also change staging and working files |

**Use Case:** Use `revert` to undo a commit on a shared branch. Use `reset` when correcting unpublished local history.

### Q40. Difference between `git reflog` and `git log`

- `git log` displays commit history reachable from the current branch.
- `git reflog` records recent movements of `HEAD` and branch references in your local repository.

**Use Case:** If you accidentally reset your branch, `reflog` may help you locate the commit you were previously working on.

```bash
git log

git reflog
```

### Q41. What is HEAD in Git?

`HEAD` is Git's reference to your current position, usually the latest commit on the branch you have checked out.

**Use Case:** When you switch from `main` to `dev`, `HEAD` moves to the current position on `dev`.

### Q42. What is the purpose of `git tag -a`?

`git tag -a` creates an annotated tag. It labels a particular commit and stores information such as the tagger, date and message.

**Use Case:** You want to mark the first stable release of your application as `v1.0`.

```bash
git tag -a v1.0 -m "First stable release"
```

### Q43. Difference between HEAD, Working Tree and Index

**HEAD**

The current commit or position in the repository.

**Working Tree**

The project files that you see and edit.

**Index**

The staging area that stores changes selected for the next commit.

**Use Case:** You edit a file in the working tree, stage it in the index and commit it to create a new snapshot.

### Q44. How do you resolve a Git Conflict?

Follow these steps:

1. Check which files have conflicts.
2. Open the conflicted files.
3. Decide which code should remain.
4. Remove conflict markers.
5. Stage the resolved files.
6. Complete the merge or continue the rebase.

Common conflict markers:

```text
<<<<<<< HEAD

Your current changes

=======

Incoming changes

>>>>>>> branch-name
```

After resolving a merge conflict:

```bash
git add .

git commit
```

For a rebase conflict:

```bash
git add .

git rebase --continue
```

**Use Case:** Two developers modify the same line. You review both changes and decide the correct final code.

### Q45. Difference between `git merge` and `git rebase`

**Git Merge**

- Combines two branches.
- Preserves branching history.
- May create a merge commit.
- Does not rewrite existing commits.

**Git Rebase**

- Reapplies commits on top of another branch.
- Creates a linear history.
- Changes commit IDs.
- Rewrites commit history.

**Use Case:**

Use `merge` when you want to preserve how branches came together.

Use `rebase` when updating your own feature branch and maintaining a clean, linear history.

```bash
# Merge main into the current branch

git merge main

# Rebase the current branch onto main

git rebase main
```

**Important:** Avoid rebasing commits already shared with teammates.

### Q46. What language is Git written in?

Git is mainly written in C. Some supporting tools and scripts use languages such as Shell and Perl.

**Use Case:** This is a basic interview question about the technology behind Git.

### Q47. How do you add a file to the Staging Area?

Use `git add <filename>` to stage a specific file.

Use `git add .` to stage changes under the current directory.

**Use Case:** You want to commit only the files related to your current feature.

```bash
git add server.js

git add .
```

### Q48. What is `git diff`?

`git diff` displays differences between versions of files or Git areas.

**Use Case:** Before committing, you want to review the exact changes made to your code.

```bash
# View unstaged changes

git diff

# View staged changes

git diff --staged
```

### Q49. What is a Git Commit Hash?

A commit hash is a unique identifier for a commit. Git uses it to identify a particular point in project history.

**Use Case:** You use a commit hash to inspect or revert a particular change.

```bash
git show <commit-hash>
```

### Q50. What is a Detached HEAD State?

A detached HEAD state means `HEAD` points directly to a commit instead of pointing to a branch.

**Use Case:** You check out an older commit to inspect an earlier version of your application.

If you make commits and want to keep them, create a branch:

```bash
git switch -c save-my-work
```

### Q51. How do you delete a Remote Git Branch?

Use the following command:

```bash
git push origin --delete feature-login
```

**Use Case:** After a feature branch has been merged, the team deletes the old remote branch.

**Note:** This does not delete your local branch.

### Q52. What is `git cherry-pick`?

`git cherry-pick` applies a specific commit from another branch to your current branch.

**Use Case:** A bug fix exists on the `dev` branch, but you need only that fix on your release branch.

```bash
git cherry-pick <commit-hash>
```

### Q53. What does `git ls-files` do?

`git ls-files` displays files currently tracked by Git.

**Use Case:** You want to check which files Git is tracking in your project.

```bash
git ls-files
```

### Q54. How do you fetch all Remote Branches?

Use `git fetch --all` to fetch updates from all configured remotes.

It does not automatically merge those changes into your current branch.

**Use Case:** You want to update information about remote branches before deciding which changes to integrate.

```bash
git fetch --all
```

---

## Section 4: Advanced Git Concepts

### Q55. What is the Git Object Model?

Git stores repository information using four main object types:

| Object | Meaning |
|---|---|
| Blob | Stores file contents |
| Tree | Stores directory structure |
| Commit | Stores a snapshot reference and commit information |
| Tag | Stores a named reference to an object |

**Use Case:** These objects help Git internally store and connect files, folders and project history.

### Q56. What is `git blame`?

`git blame` shows the last commit that changed each line of a file, along with author and commit information.

**Use Case:** You find a bug in a particular line and want to identify which commit introduced the current version of that line.

```bash
git blame server.js
```

### Q57. What is a Git Hook?

A Git hook is a script that Git automatically runs when a specific Git event occurs.

Examples:

- `pre-commit`
- `post-commit`
- `pre-push`

**Use Case:** You configure a pre-commit hook to run linting or formatting checks before allowing a commit.

### Q58. Difference between Lightweight and Annotated Tags

**Lightweight Tag**

- A simple reference to a commit.
- Does not store extra tagger information or a message.

**Annotated Tag**

- Stores additional information.
- Includes tagger, date and message.
- Commonly used for official releases.

**Use Case:** Use an annotated tag to mark an official release such as `v1.0`.

```bash
# Lightweight tag

git tag v1.0-test

# Annotated tag

git tag -a v1.0 -m "First stable release"
```

### Q59. How do you handle Large Files with Git?

Git LFS (Large File Storage) stores large file contents outside normal Git object history and keeps small pointer files in the repository.

**Use Case:** Your project contains large videos, design files or datasets. Git LFS helps manage these files without storing every full version in normal Git history.

### Q60. What is Branching in Git?

A branch is a separate line of development. It allows developers to work on features or bug fixes without directly changing another branch.

**Use Case:** You create a `feature-payment` branch to develop payment functionality while the team continues working on `main`.

```bash
git switch -c feature-payment
```

### Q61. What is a Git Submodule?

A Git submodule is a Git repository included inside another Git repository.

The main repository records the specific commit of the submodule that it uses.

**Use Case:** Your application uses a shared library that is maintained in a separate Git repository.

### Q62. How can you undo a Commit that has not been pushed?

You can use `git reset` with different options.

**1. Soft Reset**

Removes the latest commit but keeps its changes staged.

```bash
git reset --soft HEAD~1
```

**2. Hard Reset**

Removes the latest commit and discards its tracked changes from the staging area and working tree.

```bash
git reset --hard HEAD~1
```

**Use Case:** You made a local commit too early and want to correct it before pushing.

**Warning:** `--hard` can permanently discard work. Use it carefully.

### Q63. How do you squash Multiple Commits into One?

Squashing combines multiple commits into a single commit. It is commonly done using interactive rebase.

**Use Case:** You made several small commits while developing a feature and want one clean commit before sharing it.

```bash
git rebase -i HEAD~3
```

In the editor:

- Keep the first commit as `pick`.
- Change later commits to `squash` or `s`.
- Save and follow the instructions.

### Q64. How do you reset to an Earlier Commit without Losing Changes?

Use `git reset --soft <commit-hash>`.

It moves the current branch back to the selected commit while keeping changes from the removed commits staged.

**Use Case:** You want to combine recent commits or recommit your work without losing the actual code changes.

```bash
git reset --soft <commit-hash>
```

### Q65. Difference between `git reset --hard` and `git clean -fd`

**git reset --hard**

- Resets tracked files in the working tree and staging area.
- Discards uncommitted changes to tracked files.

**git clean -fd**

- Removes untracked files.
- Removes untracked directories.

**Use Case:** You want to discard unwanted tracked-file edits and separately remove temporary untracked files.

Preview untracked-file deletion:

```bash
git clean -nd
```

Remove them:

```bash
git clean -fd
```

**Warning:** Both commands can delete work. Check carefully before executing them.

### Q66. How do you apply a Patch?

Use `git apply <patch-file>` to apply changes stored in a patch file.

**Use Case:** A teammate sends you a patch containing code changes, and you want to apply those changes to your local project.

```bash
git apply fix.patch
```

### Q67. How do you set a Different Git User for One Project?

Run `git config` inside the repository without using `--global`.

**Use Case:** You use your personal Git identity for personal projects and your company identity for work projects.

```bash
git config user.name "Your Name"

git config user.email "you@example.com"
```

### Q68. How do you manage Multiple Remotes?

Use `git remote` to add, view or remove remote repository connections.

**Use Case:** You have your own fork and the original open-source repository connected to the same local project.

```bash
# Add another remote

git remote add upstream https://github.com/original/project.git

# View remotes

git remote -v

# Remove a remote

git remote remove upstream
```

### Q69. How do you configure a Pre-Commit Hook?

Create or edit the `pre-commit` script inside `.git/hooks/` and make it executable.

Git runs this script before creating a commit.

**Use Case:** You want to run linting or tests automatically before developers commit code.

On Linux/macOS:

```bash
chmod +x .git/hooks/pre-commit
```

### Q70. How do you manage Large Binary Files without Git LFS?

You can store large binary files outside the main Git repository, such as in external storage or a separate repository.

The main project can use download scripts or references to access those files.

**Use Case:** Store large build assets externally and keep only source code and instructions in Git.

### Q71. How do you use `git bisect` to find a Bug?

`git bisect` helps identify which commit introduced a bug by checking commits between a known good version and a bad version.

**Use Case:** Your application worked last week but fails now. You know an older commit worked, so you use bisect to find the commit that introduced the problem.

Start bisect:

```bash
git bisect start

git bisect bad

git bisect good <known-good-commit>
```

After testing each version, mark it:

```bash
git bisect good
```

Or:

```bash
git bisect bad
```

When finished:

```bash
git bisect reset
```

### Q72. Difference between `git stash apply` and `git stash pop`

**git stash apply**

- Restores stashed changes.
- Keeps the stash entry.

**git stash pop**

- Restores stashed changes.
- Removes the stash entry if applying succeeds.

**Use Case:** Use `apply` if you may need the stash again. Use `pop` when you no longer need that saved entry.

```bash
git stash apply

git stash pop
```

### Q73. What is Semantic Versioning (SemVer)?

The supplied source ends at the Semantic Versioning question heading. It does not include an explanation or example, so this answer is not provided in the source.

---

# Quick Revision: Important Git Commands

| Command | Purpose |
|---|---|
| `git init` | Create a new repository |
| `git clone` | Download a repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git push` | Upload commits |
| `git pull` | Download and integrate changes |
| `git fetch` | Download remote updates |
| `git branch` | Manage branches |
| `git switch` | Switch branches |
| `git merge` | Combine branches |
| `git rebase` | Reapply commits on another base |
| `git stash` | Temporarily save changes |
| `git restore` | Restore files or unstage changes |
| `git reset` | Move branch reference and optionally reset files |
| `git revert` | Undo changes through a new commit |
| `git log` | View commit history |
| `git reflog` | View recent reference movements |
| `git diff` | Compare changes |
| `git show` | Inspect a commit |
| `git cherry-pick` | Apply a selected commit |
| `git tag` | Mark a specific commit |
| `git blame` | Check line-level change history |
| `git bisect` | Find a bug-introducing commit |
| `git clean` | Remove untracked files |
| `git remote` | Manage remote repositories |

---

## Important Interview Differences

| Topic | Remember This |
|---|---|
| Git vs GitHub | Version control vs online hosting |
| Fork vs Clone | Remote copy vs local copy |
| Fetch vs Pull | Download vs download and integrate |
| Merge vs Rebase | Preserve branch history vs linear history |
| Revert vs Reset | New undo commit vs move branch reference |
| Apply vs Pop | Keep stash vs remove stash after successful application |
| Soft vs Hard Reset | Keep changes staged vs discard tracked changes |
| Lightweight vs Annotated Tag | Simple reference vs tag with metadata |
| Working Tree vs Index | Actual files vs staging area |
| Bare vs Non-Bare Repo | No working directory vs working directory |

---

**Preparation Tip:** Don't memorize only definitions. Understand the purpose of each command, when to use it and what happens to your working directory, staging area and commit history.
