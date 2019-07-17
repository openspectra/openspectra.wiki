## Handy git commands and bit of terminology.

### Clone
- We used the "git clone" command to create our initial local copy of the repository.  You can find the "repository url" on the GitHub project page in the upper right labeled "[Clone or download](https://github.com/openspectra/openspectra?nav_source=navbar)"
````
git clone <repository url>
````
- Tip: Since we're using a virtual Python environment for our dev work we created the project directory before we issued the clone command.  By default clone would have created a new directory.  To get around this on *Windows* we move to the project directory first then issue the command like this,
````
git clone <repository url> .
````
- Note the "." on the end meaning the current directory.  On linux and Mac you can also do the clone from the project's parent directory by adding the project directory's name to then of the command like,
````
git clone <repository url> <my_project_name>
````

### Status
- Gives current status of your working directory.
````
git status
````
- Information includes the branch you're on and shows any modified file in 1 of 3 categories,

**Changes to be committed:**
- First group shown with file names in green.  These files are ready to be committed and will be the next time the "git commit" command is issued.

**Changes not staged for commit:**
- Second group of files with names shown in red.  These must be "staged" with the "git add" command before they can be committed.  Once staged they will move to the first group above.
- A particular file might appear in this group and the "Changes to be committed" at the same time.  This indicates the file was changed, then staged, and then edited again.  If you commit now only the first changes that were staged will be committed.  If you want to commit both sets of changes simply "git add" the file again and then do your commit.

**Untracked files:**
- These haven't been added to source control at all, for example you'll probably see the log files generated while running the application here.  We can get git to ignore these with you guessed the git ignore command, so if this gets annoying just ask me.

### Add
- "Stages" the file, that is adds it to the "Changes to be committed" status.
````
git add <path and file name>
````
- The next commit will commit this change.  If path and file name are omitted all "Changes not staged for commit" and "Untracked files" will be staged.
- The PyCharm IDE provides an easy way to stage a files.  In the "Version Control" tool (lower left of IDE by default) select "Local Changes" tab, right click on the file.  In the popup menu choose Git -> Add.  This is my method of choice for "adding" files.

### Branches
- A repository can have multiple branches. By default the "main" branch is called "master".  We'll try to keep master in good working order all the time.  So when we need to develop new feature we "branch" off of master into a branch of our own.
````
git checkout -b my_new_branch_name origin/master
````
- Important: The "-b" option indicates the command should create a new branch.
- This command creates a new branch named "my_new_branch_name" as a copy of the "master" branch in the "origin" repository.  "Origin" is the default short name for the remote repository at GitLab we pulled the code from originally.  We use branches to do dev work that may break things then merge the changes back to master when they are stable.
- Use "checkout" **without** the "-b" to switch to the branch named "branch_name" that already exists in your local repository.
````
git checkout branch_name
````

### Remotes
- "Remotes" refer to a remote copy of the repository.  The remote itself is actually just a URL, in our case the URL to our GitLab repository which we cloned above.  Remotes also get "short name" we can refer to them by in other commands.  When you clone a repository like we did here the repository we got the code from get the default name "origin".
````
git remote -v
````
- Show your remote repository name(s).  There maybe more than one but in our case we just have one right now.  For our project the output will look something like,
````
    origin  https://github.com/openspectra/openspectra.git (fetch)
    origin  https://github.com/openspectra/openspectra.git (push)
````
- This comes in handy if you're dealing with one or more "forks", that is copies of the "main" repository.  So by convention the "main" repository is "origin" and you can give any other forks you might need to work with different short names.  We'll try to avoid forks for now as they add a bit of complexity we don't really need them right now.

### Pull
- Pulls down changes from the remote GitLab repository
````
git pull
````
- Pulls down changes from the remote GitLab repository and will attempt to merge all changed file with you local version.  If you haven't changed things locally this should go smoothly every time.  If you have changed a file locally that was also changed in the repository there could be merge errors and in this case we can resolve them manually.  If you ever get in this situation just reach out to me for help.

### Commit
- Save the current "staged" changed files in the local repository with a label for later.
````
git commit -m "my commit message"
````
- Once you're done with your changes and they have been staged use the "git commit" command to commit them locally.  They are assigned a commit identifier and are "committed" in you local copy of the repository.  There's one more step to get them to GitLab.
- Note the **-m** option above.  It's very handy to add a brief message describing your commit for easier reference later.  Note the as shown the message contents needs to enclosed in single quotes.

### Push
- Push your local commits to a remote repository.
````
pit push origin my_new_branch_name
````
- Once you have one or more commits in your local repository they can be synch'd to the GitLab repository with the "git push" command.

### Workflow notes
A typical workflow would be something like the following, assume we already cloned the repository locally.  Once you decide on a new feature or other work you want to do first create a new branch with
````
git checkout -b my_new_branch_name origin/master
````
This will create the new branch and switch your local workspace onto it.  Now you can change or add new files.  As you work save your changes as often as you like by committing them.  I like to do this every time I get some functional chunk completed.  It can be handy having more smaller commits as you go if for example you're not exactly sure where your headed.  If you've gone down the wrong path you can always abandon some work and go back to an earlier commit and start again.

When you're ready to commit "stage" the files with,
````
git add <path and file name> or in the UI, my preference.
````
When you think you're ready to commit your changes, first check to make sure everything you want in the commit is staged with,
````
git status
````
Then when all the files you want to commit are green use,
````
git commit -m "my commit message"
````
Once you have a few commits you're committed to (haha) you'll want to save them up to the GitLab repository with,
````
pit push origin my_new_branch_name
````
As time goes by your working branch might start to diverge from master due to others adding changes there.  You can keep your branch up to date with the "git merge" command.  While in your branch do,
````
git merge -m "my commit message" **master**
````
This will merge the latest from master into your branch.  Merging usually goes smoothly but there can be conflicts if the 2 version of a file are very different.  In this case a manual merge needs to be done.  The IDE can make this much easier and I'll help if you run into this situation.  Note again the **-m** option for adding a commit messages is handy.  Note, if the merge is simple enough a commit may not be needed and in that case the message will be ignored.

I usually try to push at least once a day if I've made some changes but you can do it after every commit if you like.  

Then finally when you're feature is complete and stable we'll merge them in the master branch.  To help control what is merged and when we'll do this with "**pull requests**" which can be issue from the GitLab UI.  This will notify the project admin and provide a chance to review the changes.  The project admin will then complete the merge dealing with any issue that might come up.
