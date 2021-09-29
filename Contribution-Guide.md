**This guide should be consulted before pushing anything to the repository.**

## Table of Contents
1. [Pushing changes](#pushing-changes)
2. [Working with branches](#working-with-branches)
3. [Updating branch from develop](#updating-from-develop)
4. [Things to keep in mind](#things-to-keep-in-mind)

## Pushing changes <a name="pushing-changes"></a>
After cloning the repository, the changes you make will remain on your system until you push them to the repository. This is done by staging files and creating commits before pushing. When you're satisfied with the progress on your branch, follow these steps to push your local changes to the repository:
1. `git status`
	- Notice all the files which are under the "Changes not staged for commit" section.
2. `git add <file name>`
	- This will add the file to the staging area. Make sure to only add files you have personally created or modified. You may use the output from `git status` to easily get the `<file name>` to use here.
3. `git commit -m "<commit message>`
	- Commit your changes once you have staged all the required files. Make sure the commit message is something meaningful, so the changes can be somewhat inferred from the message alone. 
4. `git push`
	- After this step your contribution is complete.
## Working with branches <a name="working-with-branches"></a>
- List all branches: `git branch -a`
- Switch to a different branch: `git checkout <branch-name>`
- Create and switch to a new branch based on the current branch: `git checkout -b <branch-name>`
- You may wish to create another branch instead of committing directly to a feature branch if the change is big and experimental and you want to preserve your work on the feature branch so far. To do this, do the following while on `<feature-branch>`:
	- `git checkout -b <exp-branch-name>`
		- Create a new branch based on `<feature-branch>` and work on it. If you are satisfied with your work, you can then merge this experimental branch into your feature branch. Commit all your changes to this branch and then move on to the next step.
	- `git checkout <feature-branch>`
		- Switch to your feature branch.
	- `git merge <exp-branch-name>`
		- This will merge your experimental branch into your feature branch. If there are any merge conflicts, refer to this [guide](https://docs.github.com/en/github/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line).
	- `git branch -d <exp-branch-name>`
		- You may now delete your experimental branch.
## Updating branch by pulling from `develop` <a name="updating-from-develop"></a>
As teams work on their own tasks and new apps are released, older feature branches will become outdated. To remedy this, you should periodically update your branch by merging with develop. I will give the commands to do this from the command line (it is possible to do this by making a pull request on the GitHub website, but doing it from the command line is preferable and easier)
Execute these following commands in order:
- `git checkout develop`
- `git pull`
- `git checkout <feat-branch-name>`
- `git merge develop`
Now, chances are there are a few merge conflicts. No problem. Open your preferred text editor. The files which have merge conflicts have markers to point out the conflict. It looks like this:
```
<<<<<<<< <feat-branch-name>
Changes you made to the file on <feat-branch-name>
========
Changes already on develop branch
>>>>>>>> develop
```
To resolve this, simply delete the <<<<<<<< , =======  and >>>>>>>  lines (delete the entire line including the branch name). Now, keep the remaining lines in between as they are (or edit them according to what you want to keep or remove). Further reference for resolving conflicts [here](https://docs.github.com/en/github/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-on-github).
After that:
- `git commit`
- `git push`
## Things to keep in mind <a name="things-to-keep-in-mind"></a>
- Do **NOT** do `git add .`
	- Doing this will stage all changes. This is considered bad practice and you may push unwanted changes to the repository.
- When staging files to be committed, select the files carefully. You **DO NOT** want to push IDE/environment-specific files to the repository. For example, VS Code creates a folder called `.vscode` and IntelliJ IDEA creates a folder called `.idea`. These should never be pushed to the repository.  
In case of such files or folders, add exceptions to `.gitignore`.  
Look at the output of `git status` and make sure the files you are staging have either been modified by you, or you are certain that file is required to be in the repository. If you are confused or unsure, ask another more experienced member.
- Obscure commit messages are to be avoided as much as possible. The commit message does **not** represent your current status with your tasks, it summarizes the changes you have committed in a coherent manner.
	- **Good** commit messages: 
		- *Improved responsiveness of post div*
		- *Implemented new search functionality*
	- **Bad** commit messages: 
		- *Made it better*
		- *Almost done with design*
- Divide your changes to encapsulate sections of your work. If you are working on multiple different things at once, it's best to separate your changes into multiple commits instead of one big one with everything included. This makes it easier for other members to discern what's changed.
- Files that are generated by the application while it runs (and folders that store these files) should **not** be pushed to the repository. This includes the following:
	- Cached static files (CSS and Javascript in `./collectstatic/CACHE`)
		- Either add an exception in `.gitignore` or delete the cached files on your system before staging files to be committed.
	- Media files created through the website or admin panel (via upload to the server).
- If you make any changes to the models in `models.py` make sure to run `python manage.py makemigrations` and commit these migration files to the repository.
- In the event that someone has made a change to the `models.py` file in an app, you might want to delete your local `db.sqlite3` file. After deleting it, run `python manage.py migrate`. In the event the change in `models.py` modified the tables in the database, not doing this may cause errors in some instances.