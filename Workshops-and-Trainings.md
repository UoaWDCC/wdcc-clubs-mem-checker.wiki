# React

# Express

# Git Cheat Sheet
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

### Stashing Changes
- #### `git stash`
  Stash your currently uncommitted changes (staged or unstaged). This removes all uncommitted changes from your files but keeps them in a stash. You can run Git stash several times to create multiple stashes. These stashes are only stored locally.

  Note: Git does not stash changes made to untracked/ignored files.

- #### `git stash apply`
  Apply the changes in the most recent stash to your current files. The stash is still kept in the stash list.

- #### `git stash pop`
  Apply the changes in the most recent stash to your current files and also delete the stash from the stash list.

- #### `git stash drop`
  Remove the most recent stash.

### Advanced
- #### `git rebase <branch>`
  Apply all new commits from a branch into the branch you are currently on.

  This is most useful when you've created a feature branch off main, new changes were pushed to main since then, and you now want to have those new changes in your feature branch. `git rebase main` will then apply all the new commits on main onto your feature branch.

  The commit history for your feature branch will now look like you just branched off the latest version of main.

  <img width="423" alt="Screen Shot 2023-05-08 at 4 35 15 PM" src="https://user-images.githubusercontent.com/79771785/236734710-a4d70321-f5d6-41d7-a637-17e5ac8bd9a8.png">

  You can also rebase your branch onto someone else's feature branch, but this is less common and generally discouraged.

  **IMPORTANT: NEVER EVER** rebase main onto another branch e.g. running `git rebase GH99-some-feature` while you are currently on main. Please don't do this.

- #### `git merge <branch>`
  This merges the changes from a branch into the branch you are currently on, automatically combining the changes on both branches into one unified version. This creates a new 'merge commit' to represent this merge change.

  If Git encounters a piece of code that was changed in both branch histories and is unable to automatically combine them, a merge conflict will pop up that you will have to resolve manually.

  <img width="459" alt="Screen Shot 2023-05-08 at 4 43 36 PM" src="https://user-images.githubusercontent.com/79771785/236735714-1ed6eaaf-4d57-487a-a2da-26449f2015d3.png">

  This kinda does similar stuff to rebasing, so generally try to use rebase over using merge.

- #### `git reset --soft HEAD~1`
  Undo the last commit by returning to the version right before your last commit. This turns the changes from your last commit into uncommitted local modifications.

  Be careful when doing this, as this changes the actual commit history.

- #### `git reset --hard origin/<branch>` (my favourite one)
  If you've screwed it all up and you want to start over, but Git is giving you conflict crap - this is the magic tool for you :)

  This will reset your current branch to match the state of the specified remote branch, discarding any local changes you have.

  e.g. If you are currently on main and you run `git reset --hard origin/main`, the files on your local main branch will now be in the same state as the remote version of main.
