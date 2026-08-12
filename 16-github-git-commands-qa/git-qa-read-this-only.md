# Git Interview Questions & Answers

## 1. What is the difference between Git, GitHub, and Git Bash?

**Git** = Version Control Tool used to track code changes and maintain version history.

**GitHub** = Online Repository Hosting Platform that hosts Git repositories and helps teams collaborate using features like Pull Requests, Code Reviews, Issues, etc.

**Git Bash** = Terminal to execute Git commands

---

## 2. What is a repository in Git?

A repository (repo) is a storage location where Git keeps all the project files along with their complete version history.

A repository contains:

- Source code
- Commit history
- Branches
- Tags
- Configuration files

**Types:**

- **Local Repository** – Stored on your machine
- **Remote Repository** – Stored on GitHub

---

## 3. How do you clone a repository?

`git clone` is used to download an existing remote repository from GitHub to your local machine.

It creates:

- Local repository
- Working directory
- Remote connection (origin)

Should be done first time when onboarding new teams.

**Commands:**

```bash
git clone https://github.com/company/playwright-framework.git

# Clone specific branch
git clone -b feature/login https://github.com/company/playwright-framework.git
```

---

## 4. What is the use of the .gitignore file?

The `.gitignore` file tells Git which files or folders should not be tracked or committed to the repository.

It helps avoid pushing unnecessary or generated files.

**Common examples:**

- Reports
- Logs
- Screenshots
- Videos
- node_modules
- Temporary files
- IDE files (.idea, .vscode)
- JAR files (if generated locally)

---

## 5. What is the purpose of the git init command?

`git init` initializes an existing project as a Git repository.

After running this command, Git starts tracking changes in the project.

It creates a hidden `.git` folder that stores:

- Commit history
- Branch information
- Configuration
- Repository metadata

**Command:**

```bash
git init
```

---

## 6. How do you check the current status of your repository?

The `git status` command shows the current state of your repository.

- **Green color files** = Already added to staging area
- **Red color files** = Not added to staging area, available in working directory

**Command:**

```bash
git status
```

---

## 7. What does the git add command do?

The `git add` command moves changes from the Working Directory to the Staging Area.

**Simple Flow:**
Working Directory → Staging Area → Local Repository → Remote Repository

**Commands:**

```bash
# Stage all files
git add .

# Stage specific file
git add filename1

# Stage multiple files
git add filename1 filename2 filename3
```

---

## 8. What is the difference between git add, git commit, and git push?

| Command        | Purpose                                           |
| -------------- | ------------------------------------------------- |
| `git add`    | Moves changes to the Staging Area                 |
| `git commit` | Saves changes in the Local Repository             |
| `git push`   | Uploads commits to the Remote Repository (GitHub) |

**Example Workflow:**

```bash
git add .
git commit -m "Added Login Tests"
git push origin feature/login
```

---

## 9. What is a branch in Git, and why do we use it?

A branch is an independent line of development.

It allows multiple developers to work on different features or bug fixes without affecting the main code.

**Branch Strategy:**

- **main/master** contains stable production-ready code
- Developers create separate feature branches for development
- After development and code review, the feature branch is merged into main

---

## 10. How do you create and switch to a new branch?

**Create and switch in one command:**

```bash
git checkout -b feature/login
```

**Or separately:**

```bash
# Create only
git branch feature/login

# Switch to existing branch
git checkout feature/login
```

---

## 11. How do you see the list of branches in a project?

**List local branches:**

```bash
git branch
```

**List remote branches:**

```bash
git branch -r
```

---

## 12. What is the difference between git clone, git fetch, and git pull?

| Command       | Purpose                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| `git clone` | Downloads the repository for the first time                                    |
| `git fetch` | Downloads the latest changes from GitHub without merging them                  |
| `git pull`  | Downloads and automatically merges the latest changes into your current branch |

**git clone:**

```bash
git clone https://github.com/company/playwright-framework.git
```

Used only once when downloading a repository.

**git fetch:**

```bash
git fetch origin
```

Downloads the latest commits from GitHub but does not merge them into your current branch. You can review the changes before merging.

**git pull:**

```bash
git pull origin main
```

Downloads the latest changes and immediately merges them into your current branch.

---

## 13. What is git merge?

`git merge` is used to combine changes from one branch into another.

It preserves the complete history of both branches and creates a merge commit (if required).

**Merge main into your current branch:**

```bash
git checkout feature/login
git merge main
```

**Merge a feature branch into main:**

```bash
git checkout main
git merge feature/login
```

**Practical Scenario:**
You are working on `feature/login`. Another developer has already merged new changes into main.

Before creating your PR, update your branch:

```bash
git pull                    # Pull latest changes from main
git checkout feature/login
git merge main              # Merge latest main into your branch
```

Now your branch contains the latest code from main, and if there are conflicts, you can resolve them before raising the PR.

**Interview Tip:** `git merge` is the safest and most commonly used approach in automation projects because it does not rewrite Git history.

---

## 14. What is git rebase?

`git rebase` is used to move your branch on top of another branch, creating a cleaner and more linear commit history.

Instead of creating a merge commit, Git replays your commits one by one on top of the latest branch.

**Command:**

```bash
git checkout feature/login
git rebase main
```

**Before Rebase:**

```
main
A──B──C

feature/login
     \
      D──E
```

**After Rebase:**

```
main
A──B──C──D'──E'
```

Your commits (D and E) are replayed after commit C.

**Interview Tip:** Rebase changes commit history (new commit IDs are created), so avoid rebasing shared branches that other developers are already using.

---

## 15. What is the difference between git merge and git rebase?

Both commands combine code from different branches, but they work differently.

| Feature           | git merge                                | git rebase                       |
| ----------------- | ---------------------------------------- | -------------------------------- |
| History           | Preserves all commits from both branches | Rewrites commit history (linear) |
| Merge Commit      | Creates new merge commit                 | No merge commit, replays commits |
| History Rewriting | No, keeps complete history               | Yes, changes commit IDs          |
| Shared Branches   | Safe for shared branches                 | Risky for shared branches        |
| Use Case          | Team projects, production branches       | Local cleanup before PR          |

**Preference:**

- **Use Merge** in most cases because multiple team members work on the same repository, and Merge preserves the complete history without rewriting commits
- **Use Rebase** locally to keep the commit history clean before creating a Pull Request

---

## 16. What happens during a merge conflict, and how do you resolve it?

A merge conflict occurs when Git cannot automatically combine changes because the same lines of the same file were modified in different branches.

Git stops the merge and asks you to resolve the conflict manually.

**Example Scenario:**

```bash
git checkout feature/bugfix
git merge main
```

Git shows the conflicts in one or multiple files and stops the merge.

**Conflict Marker in File:**

```
<<<<<<< HEAD
timeout = 30;
=======
timeout = 60;
>>>>>>> main
```

**Resolution Steps:**

1. Open the files in your IDE
2. Select the changes you want to keep and remove the unwanted code
3. Save the file
4. Stage the resolved files: `git add .`
5. Create a new commit: `git commit -m "Resolved merge conflicts"`
6. Push the code: `git push origin feature/bugfix`
7. Raise PR

**Prevention Tips:**

- Conflicts only happen when both branches modify the same file in the same lines and Git doesn't know what to accept/reject
- In big teams, let team members take ownership of modules so the same file is not used for development by multiple teams
- Before pushing the branch, make sure latest main code is pulled and merged with your branch

---

## 17. In your automation project, how do you manage code between team members using Git?

**Workflow:**

1. **Initial Setup:** Framework is cloned for the first time
2. **Feature Development:** Team members create new branch and do automation development
3. **Before PR:**
   - Pull latest code of main/master branch
   - Make sure merge conflicts are not there
   - Merge main code to your branch locally
4. **Raise PR:** Push branch and raise PR, assign to respective team members for code reviews, specify what new features have been developed
5. **Code Review:** Other team members review the code
   - If comments are there, team member works on feedback and raises the PR again
   - If no comments, proceed to merge
6. **Merge:** Merge code to main or master branch
   - If no conflicts, merge is done
   - If conflicts, resolve them
7. **Daily Practice:** Push code to remote repo at end of day
   - While merging main/master to your branch, pull the latest code

---

## 18. You pushed code with a bug. How do you revert your last commit?

If the buggy commit has already been pushed to the remote repository, use `git revert`.

`git revert` does not delete the commit. Instead, it creates a new commit that reverses the changes made by the selected commit.

This is the safest way to undo changes on shared branches because it does not rewrite Git history.

**Steps:**

```bash
# View commit history
git log

# Copy the commit ID, then run:
git revert <commit-id>

# Example:
git revert a45b2c8

# Finally, push the new revert commit:
git push origin main
```

**Framework Example:**

Suppose you pushed a commit that accidentally deleted all API tests.

Instead of deleting history using `git reset`, use:

```bash
git revert <commit-id>
```

This restores the deleted files while preserving the project's history.

**Rule:** For shared branches (main, develop), always prefer `git revert` over `git reset`.

---

## 19. What is git stash, and when would you use it?

`git stash` temporarily saves your uncommitted changes and makes your working directory clean.

Later, you can restore those changes whenever you want.

It is useful when you need to switch branches but don't want to commit incomplete work.

**Commands:**

```bash
# Save current changes
git stash

# View all stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{0}

# Delete stash
git stash drop stash@{0}
```

**Note:** `git stash` only stashes staging changes, not working directory changes.

---

## 20. What is the difference between git reset, git checkout, and git revert?

Although all three can undo changes, they are used for different purposes.

| Command          | Purpose                                               | Rewrites History |
| ---------------- | ----------------------------------------------------- | ---------------- |
| `git checkout` | Switch branches or restore files                      | No               |
| `git reset`    | Move HEAD to an older commit (rewrites local history) | Yes              |
| `git revert`   | Undo a commit by creating a new commit                | No               |

**git checkout:**

- Switch between branches or restore files

```bash
git checkout feature/branchname
git checkout -- filename  # Restore file to last commit
```

**git reset:**

- Moves HEAD back to a previous commit
- Changes your local commit history

```bash
git reset --soft <commit-id>
git reset --mixed <commit-id>
git reset --hard <commit-id>
```

**git revert:**

- Creates a new commit that reverses an earlier commit

```bash
git revert <commit-id>
```

**When to use:**

- If the commit is already pushed and shared with the team → use `git revert`
- If the commit exists only on your local branch → `git reset` is usually fine

---

## 21. Explain git reset --soft, git reset --mixed, and git reset --hard

Suppose you have committed your code in local repo and want to undo the commit.

**git reset --soft**

Moves HEAD back to an older commit but keeps all changes staged.

```bash
git reset --soft <commit-id>
```

- HEAD will be at given commit-id
- Changes will be removed from commits but kept in staging area
- Use when: You want to re-commit with different message

**git reset --mixed (default)**

Moves HEAD back to an older commit and removes staging, but keeps changes in working directory.

```bash
git reset --mixed <commit-id>
# Or simply:
git reset <commit-id>
```

- HEAD will be at given commit-id
- Changes removed from both commit and staging area
- Changes still available in working directory
- Use when: You want to redo changes before staging

**git reset --hard**

Completely deletes the changes from local repo, staging area, and working directory.

```bash
git reset --hard <commit-id>
```

- Permanently deletes changes
- Removed commits will be completely gone
- Use when: You want to discard all changes permanently

**Important Notes:**

- Prefer `git reset` only when you haven't pushed changes to GitHub (local repo only)
- For GitHub/shared branches, prefer `git revert` since it keeps commit history and makes changes with new commit ID

---

## 22. What is git cherry-pick, and when would you use it?

`git cherry-pick` copies specific commit(s) from one branch and applies them to another branch without merging the entire branch.

**Command:**

```bash
git checkout feature/bugfix
git cherry-pick <commit-id>  # commit-id from different branch will be applied to bugfix
```

**Use Case:**

You need specific commits from different branches without merging the entire branch.

```bash
# If you have multiple branches and need specific commits:
git cherry-pick <commit-id-1>  # From branch A
git cherry-pick <commit-id-2>  # From branch B
```

This applies only the selected commits instead of merging whole branches.

---

## 23. You made changes in the wrong branch. How do you move the commits to the correct branch?

**Solution:** Use `git cherry-pick` command

**Steps:**

```bash
# 1. Get the commit ID from the wrong branch
git log
# Copy the commit-id

# 2. Switch to the correct branch
git checkout correct-branch

# 3. Cherry-pick the commit
git cherry-pick <commit-id>

# 4. Remove from wrong branch (optional)
git checkout wrong-branch
git reset --hard HEAD~1  # Remove last commit from wrong branch
```

---

## 24. What is a Pull Request (PR)? How do you create a Pull Request?

A Pull Request (PR) is a request to merge changes from one branch into another (usually main or develop).

**How to Create:**

1. Push your feature branch to GitHub
2. Click on "Compare & Pull Request" button on GitHub
3. Add PR title and description
4. Select the target branch (main/develop)
5. Assign reviewers
6. Click "Create Pull Request"

**PR Details Should Include:**

- What new features or fixes have been developed
- Why the changes are needed
- Any breaking changes or dependencies

---

## 25. How do you resolve merge conflicts in a GitHub Pull Request?

**Steps:**

1. **Identify Conflicts:** GitHub shows which files have conflicts in the PR
2. **Update Local Branch:**
   ```bash
   git pull origin main
   git checkout your-feature-branch
   git merge main
   ```
3. **Resolve Conflicts:** Open conflicted files in IDE
   - Select the changes you want to keep
   - Remove the unwanted code
   - Delete conflict markers
4. **Stage and Commit:**
   ```bash
   git add .
   git commit -m "Resolved merge conflicts"
   git push origin your-feature-branch
   ```
5. **Update PR:** The PR will automatically update with resolved conflicts
6. **Merge:** Once approved, merge to main

---

## 26. What is the difference between a Fork and a Branch?

| Aspect             | Branch                              | Fork                                                           |
| ------------------ | ----------------------------------- | -------------------------------------------------------------- |
| Location           | Created inside the same repository  | Creates a copy of the repository under your own GitHub account |
| User Type          | Used by team members                | Mostly used by external contributors                           |
| Repository History | Shares repository history           | Independent repository                                         |
| Common Usage       | Common in company projects          | Common in Open Source projects                                 |
| Access Control     | Same permissions as main repository | Separate repository you own                                    |

---

## 27. How can you protect branches in GitHub (for example, disallow direct push to main)?

GitHub provides **Branch Protection Rules**.

These rules prevent accidental changes to important branches like:

- main
- master
- develop

**Common Protections Include:**

- No direct push to main (require PR)
- Mandatory Pull Request for changes
- At least one approval required
- CI/CD checks must pass before merge
- Prevent force push (`git push -f`)
- Prevent branch deletion

**How to Set Up:**

1. Go to Repository Settings
2. Navigate to "Branches"
3. Click "Add Rule" under Branch Protection Rules
4. Enter branch name pattern (e.g., main)
5. Enable desired protections
6. Save rules

---

## 28. What is a Personal Access Token (PAT), and why is it used?

A Personal Access Token (PAT) is a secure authentication token provided by GitHub.

**Why Use PAT:**

- Alternative to password-based authentication
- More secure for API calls and Git operations
- Can set specific permissions/scopes
- Can be revoked independently
- Recommended for automation and CI/CD

**When to Use:**

- HTTPS push/pull operations
- GitHub API calls
- Automation scripts
- CI/CD pipelines

**Security Best Practices:**

- Store securely (never commit to code)
- Use environment variables
- Rotate regularly
- Use minimal required permissions
- Revoke unused tokens

---

## 29. How do you generate SSH keys and configure GitHub on your local machine?

SSH keys provide secure authentication without passwords.

**Generate SSH Key:**

```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

**Steps:**

1. Press Enter to accept default file location (`~/.ssh/id_rsa`)
2. Enter a passphrase (optional but recommended)
3. Confirm passphrase

**Files Created:**

- `~/.ssh/id_rsa` - Private key (keep secret)
- `~/.ssh/id_rsa.pub` - Public key (share with GitHub)

**Add Public Key to GitHub:**

1. Copy public key:
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```
2. Go to GitHub Settings → SSH and GPG keys
3. Click "New SSH key"
4. Paste the public key
5. Add a title and click "Add SSH key"

**Test Connection:**

```bash
ssh -T git@github.com
```

**Use SSH with Git:**

```bash
# Clone with SSH
git clone git@github.com:company/playwright-framework.git

# Change existing remote from HTTPS to SSH
git remote set-url origin git@github.com:company/playwright-framework.git
```

---

## 30. Your team works in different time zones. How do you manage pull requests and avoid conflicts?

**Best Practices:**

1. **Clear Code Ownership:**

   - Assign ownership of specific modules to team members
   - Prevents multiple people working on the same files
2. **Pull Before Push:**

   - Always pull latest main before pushing your branch
   - Merge main into your branch to catch conflicts early

   ```bash
   git pull origin main
   git checkout your-branch
   git merge main
   ```
3. **Async Code Review Process:**

   - Use PR templates with clear descriptions
   - Leave detailed comments for reviewers
   - Allow adequate time for review in different zones
4. **Automated CI/CD:**

   - Run tests automatically on PR creation
   - Catch issues before human review
   - Reduces back-and-forth communication
5. **Daily Code Sync:**

   - Team members push code at end of their day
   - Others pull at start of their day
   - Reduces merge conflicts
6. **Communication:**

   - Document which files/modules you're working on
   - Use team chat or Slack to notify about big changes
   - Ask permission before modifying shared utilities
7. **Frequent Merges:**

   - Merge main into your branch regularly
   - Don't let feature branches drift too far from main
   - Smaller, frequent merges are easier to handle
8. **Rebase vs Merge:**

   - Use merge to preserve history
   - Avoid rebasing shared/active branches

**Example Daily Workflow:**

```bash
# Morning: Pull latest code
git pull origin main
git checkout your-feature-branch
git merge main

# Work on your code...

# End of day: Commit and push
git add .
git commit -m "Added tests for feature X"
git push origin your-feature-branch
```

---

## Key Takeaways for Interviews

✅ **Always use `git merge` for team projects** - preserves history and safe for shared branches

✅ **Use `git revert` for remote/shared branches** - creates new commit instead of rewriting history

✅ **Use `git reset` only locally** - rewrites history, not safe for shared branches

✅ **Pull latest main before pushing** - avoids conflicts and keeps branch up-to-date

✅ **Clear commit messages** - helps team understand what changed and why

✅ **Branch protection rules** - prevent accidental changes to critical branches

✅ **Code ownership** - prevents multiple developers working on same files

✅ **Frequent communication** - especially important across time zones
