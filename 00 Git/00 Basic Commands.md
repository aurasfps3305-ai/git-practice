
## What is git

Git is a version control/tracking software




## Basic Git Commands

'git init' - creates the .git directory and initializes the repo (locally).
If you want to remove git tracking locally, you can run 'rm -rf .git' in the directory with the '.git' directory.

'git status' - shows us the status which includes things such as:

- files that are being tracked
- anything you added to be staged
- the branch you're on
- etc

'git add [filename1] [filename2] [....]' - stages the listed files

'git add .' - stages everything in this directory

'git commit -m "commit message"' - saves a commit or snapshot of the current state of the project