# 1. Introduction to Git
- **What is Git?**
  - Git is a distributed version control system.
  - It helps track changes in your files and enables collaboration on coding projects.

- **Why use Git?**
  - Version history, collaboration, and code integrity.

***

# 2. Installing Git
## For macOS Users
### 1. Open Terminal
### 2. Check if Git is already installed:
```bash
git --version
```
### 3. If not installed, use Homebrew:
* Install Homebrew (if not already installed):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
* Install Git:
```bash
brew install git
```
### 4. Verify installation:
```bash
git --version
```
## For Windows Users
### 1. Download Git from [git-scm.com](https://git-scm.com/)
### 2. Run the installer.
* Choose "Use Git from Git Bash only" for simplicity.
* Select your preferred text editor during setup (e.g., VS Code or Notepad++).
### 3. Verify installation:
* Open Git Bash and run:
```bash
git --version
```
***

# 3. Configuring Git
### 1. Set your identity (applies to both macOS and Windows):
```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```
### 2. Check your configuration:
```bash
git config --list
```
***

# 4. Git Basics: Getting Started
### To initialize repository
* Create a new Git repository:
```bash
git init
```
* To clone an existing repository:
```bash
git clone <repository-url>
```
### Stage and Commit Changes
* Check the status of your repo
```bash
git status
```
* Stage changes:
```bash
git add <file>  # Add a specific file
git add .       # Add all files
```
* Commit changes:
```bash
git commit -m "Your commit message"
```
* View commit history:
```bash
git log
```
# 5. Branching and Merging
### Working with Branches
* Create a new branch:
```bash
git branch <branch-name>
```
* Switch to a branch:
```bash
git checkout <branch-name>
```
* Combine both commands:
```bash
git checkout -b <branch-name>
```
### Merging Branches
* Switch to the branch you want to merge into (e.g., main)
```bash
git checkout main
```
* Merge another branch: 
```bash
git merge <branch-name>
``` 
### Deleting Branches
```bash
git branch -d <branch-name>
```
# 6. Remote Repositories
### Connect to a Remote Repository
* Add a remote:
```bash
git remote add origin <repository-url>
```
* Verify remotes:
```bash
git remote -v
```

### Push changes
* Push commits to remote repository:
```bash
git push origin <branch-name>
```
* Push and set the upstream branch
```bash
git push -u origin <branch-name>
```
### Pull changes
* Fetch changes in the remote repository:
```bash
git fetch
```
* Pull and merge updates from the remote repository:
```bash
git pull
```
# 7. Advanced Git Commands
### Undoing changes
* Unstage a file
```bash
git reset <file>
```
* Revert changes in a file
```bash
git checkout -- <file>
```

* Undo commit but keep changes
```bash
git reset --soft HEAD~1
```
### Rebasing
* Reapply commits on top of another branch
```bash
git rebase <branch-name>
```
### Stashing
* Temporarily save changes
```bash
git stash
```
* Restore stashed changes
```bash
git stash apply
```

# 8. Common Errors
### 1. Detached HEAD : Reattach to branch
```bash
git checkout <branch-name>
```
### 1. Failed push : (Non-Fast-Forward)
```bash
git pull --rebase
git push
```

# 9. Expert Level Git
### Git Aliases
* Create shortcuts for frequently used commands:
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
```
### Cherry picking
* Apply a specific commit to your branch:
```bash
git cherry-pick <commit-hash>
```
### Git Tags
* Mark specific point in history
```bash
git tag -a <tag-name> -m "Tag message"
git push origin <tag-name>
```
### Working with sub modules
* Add a submodule
```bash
git submodule add <repository-url>
```
* Update submodules
```bash
git submodule update --remote
```




