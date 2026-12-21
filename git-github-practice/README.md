# Git & GitHub Practice Project

A tiny **Task Tracker** website for practising Git and GitHub.

## Run it
1. Extract this ZIP.
2. Open `index.html` in your browser.
3. Add tasks, mark them complete, and delete them.

No installation or build tools are required.

## Git practice ideas
Follow these in order. Run commands from this project folder.

### 1. Start a repository
```bash
git init
git status
git add .
git commit -m "Initial task tracker project"
```

### 2. Connect to GitHub
Create an empty repository on GitHub named `git-github-practice`, then:
```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/git-github-practice.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username.

### 3. Practise branches
```bash
git switch -c feature/task-counter
```
Make a small change, then:
```bash
git status
git add .
git commit -m "Add task counter"
git push -u origin feature/task-counter
```
Open GitHub and create a Pull Request into `main`.

### 4. Practise updating your local copy
After merging the Pull Request on GitHub:
```bash
git switch main
git pull
```

### 5. Practise a merge conflict
Create a branch and edit the same line in `README.md` on two different branches. Commit both changes, then merge one branch into the other. Resolve the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), save, and commit.

### 6. Practise .gitignore
Create a temporary file named `notes.tmp`. It is already covered by `.gitignore`. Check with:
```bash
git status
```

## Useful commands
```bash
git log --oneline
git diff
git branch
git switch main
git remote -v
git stash
git stash pop
```

Have fun learning!
