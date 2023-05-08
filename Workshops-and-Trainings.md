# React

# Express

# Git Cheatsheet
### Dev Basics
- #### `git clone <repo>`
  Replace <repo> with the repo URL to clone to your local machine.

- #### `git pull`
  Pull all latest changes to your local machine for the branch you're currently on.

- #### `git add .`
  Stage all the changes you've currently made. Anything that has been staged can then be committed, but any changes not staged will not be included in any commits.

- #### `git add <directory or file>`
  Stage only the changes for the specified file or for all files in the specified directory.

- #### `git status`
  View list of all files that are currently staged, unstaged, and untracked.

- #### `git commit -m <message>`
  Commit all the changes that are currently staged to the branch you are currently on.

- #### `git log`
  View list of entire commit history for the branch you are currently on.

- #### `git push`
  Push all commits to the remote repo to the branch you are currently on. You may be asked to run `git push --set-upstream origin <branch>` - you only need to do this the first time you push to a remote branch, and then you can just use `git push` for any subsequent pushes.




### Branches
- #### `git branch`
  See all the branches stored on your local machine (any branch you've checked out at least once will be on here).

- #### `git branch -r`
  See all branches on the remote repository.

- #### `git checkout <branch>`
  Switch to an existing branch.

- #### `git checkout -b <branch>`
  Create a new branch on your local machine.

- #### `git branch -m <new-name>`
  Rename the branch you are currently on.

- #### `git branch -d <branch>`
  Delete a branch on your local machine. Make sure you checkout to a different branch as you won't be allowed to delete a branch you are currently on.
  
  This is useful for when you accidentally create a new branch and want to delete this before you've pushed it.