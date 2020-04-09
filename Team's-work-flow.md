* The main team repository is called `upstream`.
* Once you receive access to this repository, make a fork of the `upstream`. This new repository will be called `origin`.
* Next, clone the repository (`origin`) on your development machine: `git clone [your repo ssh url]`.
* Then add the `upstream`: `git remote add upstream [upstream repo ssh url]`.
* We are currently only using the `master` branch, but may also decide to use a `release` branch in the future.
* To make sure your branch on your `origin` repository is up-to-date: 
`git pull upstream master`
`git push origin master`
* Commit as often as possible when you make changes to your work: 
`git add [file to be committed]`
`git commit -m "commit message"`
`git push origin [branch name]`
* When you are done, push the branch to the upstream repo so others can access it: `git push upstream [branch name]`.
* After this, create a pull request from this new branch to the upstream release branch.