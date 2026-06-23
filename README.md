# GitHub Practice

I am learning how commits and pushes work.

## Commands I practiced

```bash
cd path/to/github-practice

git init
git status
git add .
git commit -m "Initial commit"
```

```bash
git branch -M main
git remote add origin https://github.com/Jack5603/github-practice.git
git push -u origin main
```

## What I learned

Git tracks changes in a project folder while your working on the project.

Projects are called Repo's.

A Commit is a checkpoint, which you can save.

Github is where the code is published online, on the onlince cloud.

The basic flow is:
1. Change a file
2. git status
3. git add .
4. git commt -m "message"
5. push to Github

then Commit that change.
cd ~/Documents/github-practice
git status
git add README.md
git commit -m "Add Git notes"
git log --oneline