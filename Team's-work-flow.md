1. The main team repository is called `upstream`.
2. We are currently only using the `master` branch. But more branches may be added in the future.
3. To make sure your branch on your `origin` repository is up-to-date: `git pull upstream master` and `git push origin master`.
4. Commit as often as possible when you make changes to your work: `git add [file to be committed]`, `git commit -m "commit message"` and `git push origin [branch name]`.
5. When you are done, push the branch to the upstream repo so others can access it: `git push upstream [branch name]`.
* After this, create a pull request from this new branch to the upstream `master` branch.