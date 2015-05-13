 Add existing project to Github

Create git repo locally

We need to add a repository for your project. Git is a distributed version control system, so each machine has its own repository. This is different to centralised version control systems like Subversion, which have a single, central, repository.

Go to your project

$ cd my_project

Initialise the repository

$ git init - if git is not recognized then you have not defined in the path - environment variable

You should see the following message:

Initialized empty Git repository in /path/to/my_project/.git/

Add all your files to the repo:

$ git add *

Check to see that there are changes to be committed:

$ git status

You should see something like this:

# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#   new file:   Scripts

In this case, Scripts and git files i have in my project.

Commit the files.

$ git commit -m "First commit" - give your message in replacement of "First commit" 

You should see something like this:

[master (root-commit) 8201309] First commit
 2 files changed, 74 insertions(+), 0 deletions(-)
 create mode 100644 .gitattributes
 create mode 100644 Scripts

Create Github project

Head over to Github and create a new project.
Create new Github repo
Add Github as remote origin

Now we need to push our changes to Github.

Go to the Github page for the repo. You will should see the URL for the Github repo, which you need to copy.

Get URL of Github repo

Add this as the remote origin:

 $ git remote add origin - url - https://github.com/yourname/my_project.git - (https://github.com/Hospira-MedNet/protractor.git

Pull from Github to local:

$ git pull origin master - Pulling the master code to merge

And finally, push the code to Github: -pushing with the latest code to master again

$ git push origin master

You should see something like this:

Username for 'https://github.com': srikanth.kuppuswamy@hospira.com
Password for 'https://srikanth.kuppuswamy@hospira.com@github.com':
Counting objects: 19, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (18/18), done.
Writing objects: 100% (18/18), 4.33 KiB | 0 bytes/s, done.
Total 18 (delta 5), reused 0 (delta 0)
To https://github.com/Hospira-MedNet/protractor.git
27297ff..93e0eec  master -> master
