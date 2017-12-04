# Getting started with Git

I think by now all of you know that we are going to be following a task-based approach. We'll be giving you a task and the resources needed, and you guys will submit the code. This submission process will take place via GitHub, so we expect everyone to acquire at least a working knowledge
of Git. 

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
A Version Control System (VCS) is a used to keep every version of an image or layout(which you would most certainly want to) if you are or want to be a graphic or web designer. It allows you to revert selected files back to a previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a VCS also generally means that if you screw things up or lose files, you can easily recover. In addition, you get all this for very little overhead.
I'm going to go through the steps needed to submit your code in this post.

## Step 1: Signing up for Git
 
Go to https://github.com/ and sign up. If you're already signed up,
directly login.

## Step 2: Repositories

Github stores code in repositories, which you can basically think of as folders for your code. Multiple people can collaborate on one repo and work together. Once you login, go to the repo that has been created for the winter project.

## Step 3: Installing Command Line Interface or Git Bash

You can work via the Github desktop app, but learning how to navigate your way around the command line is essential, so we suggest using the command line. Linux/Mac users can directly access git via the terminal, but windows users cannot. So all those who use Windows, download and
install a software called Git Bash.

https://git-scm.com/downloads

## Step 4: Cloning a Repo

In this step we clone the existing repo. Cloning essentially means creating a copy of the repository on your local computer. This is done by the command git clone. When you click the green button on the repo page which says clone/download, you'll see a link. Navigate to the desired directory through git bash, and then type
the command below where the link is to be replaced by https://github.com/EkamWalia/Winter-Web-17.git
```
 git clone <link>
```

## Step 5: Creating a Branch

Once you have cloned the repo, navigate into it using the change directory command in your terminal or git bash

``` 
cd <reponame>
```

In this Winter Project, all you guys will be creating your respective branches and be working on them. The default branch name in Git is master. To create a new branch with your name, we use the command 
```
git branch <yourname>
```

Now, to switch from the master to your branch, we run the git checkout command
```
git checkout <yourname>
```
You guys can do both together also using the following command

```
git checkout -b <yourname>
```

## Step 6: Add and Commit 

Create a new folder with your name, and inside this folder, create any empty .txt file and save it with yourname.txt. Since this is done locally, the changes won't show up on the repo. 
However, if you go to the project directory through terminal/git bash and execute the command 
git status, you’ll see there are changes.
Here we have two commands, add and commit. Add adds the new changes made to a staging area, where it prepares to be committed. After that when you use the git commit command, it commits these changes. The syntax for these commands is :
```
git add .
git commit -m"My first commit"
```

```.``` specifies to add all changes.
Specifying a particular set of files will add only those files to commit. For example,

```git add index.js ```

This command will add only the index.js file to the commit.

## Step 7: Push

Once the changes have been committed, you need to push these changes to your branch 
online. The command for this is

```
git push origin <yourname>
```

Following which you will be asked for your username and password. If everything goes correctly, the changes will be pushed. Now when you navigate to the repo on github, you should see a folder with your name having a .txt file in it.

I'm not going to go into the details of what stuff like origin, master and merging mean, as it isn't entirely needed right now. But I'll give you guys a few resources for whoever is interested. Following these basic steps will be how you guys will be submitting your code for each of the tasks. Code for each task will go into your own folder. So everytime you want to upload something, make changes locally inside your own folder, add, commit and push to your respective branch.
I want each one of you to try this out within the next two days. Any doubts can be asked here, or feel free to PM any one of us.

For those who want to understand what the commands I’ve specified here mean and to get a better understand of how Git works, refer to the following links:


## Further Reading
https://try.github.io/

https://www.sitepoint.com/git-for-beginners/

https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is

## Link to the documenetation
https://git-scm.com/book/en/v2

Try getting started with git in a day or two, so that we can move forward with the actual Web Dev
tasks :)


