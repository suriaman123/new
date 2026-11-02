<!--written by Aman Suri-->

# Git Branches 

## 1. What is a Git Branch?

A branch is an independent line of development within the same Git repository.

For example, you might have:
- main – Your stable, main project.
- branch2 – A new feature you're developing.

Both branches belong to the same repository. You do not need to create a separate project folder for every branch.

## 2. Creating a New Branch

Suppose you're currently working on main and wants to create a new branch and switch to it:

> git switch -c branch2

This command creates a new branch called branch2 and automatically switches to it.

You can check your current branch using:
> git branch

The * indicates your currently active branch.


## 3. How Does Switching Branches Work?

Git actually changes the files in your local working directory when you switch branches. It does not simply hide them.

Imagine your branches look like this:

Branch 1:
readme.md
my-project/
├── index.js
├── app.js
└── config.js


Branch 2:
readme.md
my-project/
├── index.js
├── app.js
├── config.js
└── dashboard.js


You are currently on branch2.

Now we you execute 
> git switch main

Git updates your working directory to match main:
- dashboard.js disappears because it doesn't exist in main.
- Files are restored to their main versions.
- Files shared by both branches remain available.


When you switch back:
> git switch branch2

Git restores the files and versions belonging to branch2.


Important: Git removes files from your working directory when necessary, but committed changes are preserved in the Git repository. They are not permanently deleted.


## 4. Committing Changes

Changes you make on a branch belong to that branch's working state.

For example, while working on branch2:

> git add .
> git commit -m "Added dashboard feature"


This creates a commit on branch2. Switching to main will not automatically transfer that commit to main. Each branch maintains its own history of commits.


## 5. Pushing Changes to GitHub

GitHub does not automatically modify your local files.

The relationship works like this:

Command	What it does
> git add .	    #Stages local changes
> git commit	#Saves changes locally
> git push	    #Uploads commits to GitHub
> git pull	    #Downloads and integrates remote changes
> git fetch 	#Downloads remote changes without integrating them


To push branch2 for the first time:
> git push -u origin branch2

After that, you can usually just use:
> git push


To push main:
> git switch main
> git push



## 6. What About Uncommitted Changes?

Suppose you're working on branch2 and have modified some files, but haven't committed them yet.

If you try switching branches:
> git switch main

Git might:
- Allow the switch if your changes won't conflict.
- Prevent the switch if it would overwrite your uncommitted changes.


To temporarily save unfinished changes, use:
> git stash

Now you can switch branches:
> git switch main

When you return to branch2, restore your changes:
>git switch branch2
> git stash pop

>> Note: git stash pop restores the changes and removes that stash entry if successful. Stashing is temporary storage, not a substitute for committing important work.


## 7. Working on Two Branches Simultaneously: Git Worktrees

Normally, one working directory can have only one branch checked out at a time. But what if you want to work on two branches simultaneously, perhaps using two VS Code windows?

Git provides a feature called worktrees.

Create another working directory:

> git worktree add ../my-project-branch2 -b branch2

Your folders will look like this:
readme.md
projects/
├── my-project/           (main)
└── my-project-branch2/   (branch2)


Unlike cloning or copying the entire repository, worktrees share the same underlying Git repository data. Each worktree has its own working files, so you can work on both branches simultaneously.


Useful commands:

> git worktree list     # List all worktrees

> git worktree remove ../my-project-branch2   # Remove a worktree


## 8. A Typical Workflow

For everyday development, this is a simple workflow:

Step 1: Start on main
```
git switch main
git pull
```

Step 2: Create a feature branch

`git switch -c feature/dashboard`


Step 3: Make changes and commit
```
git add .
git commit -m "Add dashboard"
```

Step 4: Push your feature branch

`git push -u origin feature/dashboard`


Step 5: Switch back to main

`git switch main`


Your working directory will now reflect the files and versions from main.


Step 6: Return to your feature branch

`git switch feature/dashboard`


Your committed feature changes will be there again.


## 9. Useful Commands Cheat Sheet
	
| Command  | Purpose |
| -------------     |:-------------:|
| git branch	    | List local branches |
| git branch -a	    | List local and remote branches |
| git switch main	| Switch to main |
| git switch -c new-branch	| Create and switch to a branch |
| git branch -d branch-name	| Delete a merged local branch |
| git status	    | Check working directory status |
| git log --oneline --graph --all	| View commit history |
| git stash         | Temporarily save uncommitted changes |
| git stash pop     | Restore stashed changes |
| git push          | Push current branch |
| git pull          | Pull changes for current branch |
| git fetch         | Fetch remote updates |



## The key takeaway:

You do not need multiple copies of your project to work with multiple branches. Git manages different versions of your files and updates your local working directory whenever you switch branches.


