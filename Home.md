Welcome to the global-game-jam-2022 wiki!

### The following is a general Git workflow for many software development companies.

## Git Workflow guideline:
### (local workflow)
0. `git pull` from `main` to get the latest production branch updates
1. `git add` your desired changes to stage them for the next commit
2. `git commit` to create a save point for your new work
3. `git push` to copy your saved work to the GitHub server

### (remote workflow)
0. `git pull` from your branch
1. goto local workflow step 0

### (when it's time to merge into the production branch)
4. Login to GitHub
5. Create a merge request for your branch

### (during a merge request review)
6. Resolve any compatibility problems that arise with main branch
7. Assign & Inform merge request reviewer
7.c. Optimize/Refactor code
7.d. Redo steps #0-3, then return to step 6.

8. You should be able to merge your branch after approval via GitHub's interface

### (SOMETHING WENT WRONG, AND NOW NOTHING WORKS! HELP ME!)
0. `git log` should tell you what the last commit tags were
1. `git reset --hard <commit tag>` will restore your branch to as it was for that `<commit tag>`