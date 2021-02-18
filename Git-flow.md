# The first step
On local:
1. Init project
`git init`
2. Git add all change on local
`git add -A`
3. Commit all change
`git commit -m 'The first commit'`
On github
1. Create repo
2. Get link repo
Go back to local
1. Git clone repo
`git clone https://github.com/<YourUserName>/demo`
2. Open folder after clone and create new branch
`git checkout -b new_branch`
3. Create a new remote for the upstream repo
`git remote add upstream https://github.com/<YourUserName>/demo`
4. Check status
`git status`
# The second step
After change your code, you must pull master branch, and mere it with new_branch
On master branch:
`git pull origin master`
Check out to new_branch
`git checkout new_branch`
Merge master with new_branch
`git merge master`
Fix conflict if it have
Add all change
`git add -A`
Commit changed
`git commit -m "All conflict have been fixed"`
Upload to github
`git push origin new_branch`
Create new pull request, and merge with master