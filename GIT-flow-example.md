When working with git repositories, it's important to remember some concepts in order to achieve better control over it. Let's briefly go over some of them, and then move on to a basic working flow.

## Separation of areas

When using GitHub, repositories that we see are called remote repositories, because they are in an external "hub" or server, in this case, GitHub itself. In order to work with a repository in this hub, we have to clone it to our local machine.

When we clone a repository, we make a copy of it, its commit history and other git related information into our local machine. Modifying code locally won't change anything in the remote. The same way, new code that arrives at the remote repository won't be available in our local copy. One can compare "cloning" a repository, to "downloading" it, although not the same thing, it's similar, the difference here is that we are not only downloading the code files, but also the git files.


## Using git

With that in mind, there are advantages in cloning over downloading, first, we have all the git commands to easily go through git history, also, if we want to get updates from the remote repository, we can do that by "fetching" its changes. We can checkout remote branches, make new commits send code back to the repository and much more.

Commits are created locally, in order to send commits to the remote repository we have to "push" them to a branch, new commits in the remote repository have to be fetched and pulled into a local branch.

In general, public git repositories are protected against unknown users, so only maintainers can send code to it. In order to contribute to these, we have to work on a different repository, and then open a pull request to the official repository, maintainers of the official repository will then analyze the code changes and approve/disapprove your request.

But, how all of this works?

## The git fork flow

Ok, let's start by choosing a repository to work with, for the sake of simplicity, I will use this repository (KnowledgeHub).

The first thing we have to do is cloning it locally:
```
git clone https://github.com/mentoring-projects/KnowledgeHub.git
```

Running this will create a folder KnowledgeHub in our current location, so we have to `cd KnowledgeHub` in order to enter our local copy the repository we have just cloned.

Ok, once in it, we can use `git status` to see our local changes, `git log` to see the log of commits in this branch, `git branch` to see our local branches, or `git branch -a` to see both local and remote branches.

If you type `git remote -v` you will notice there will be 2 entries, one for push and one for fetch. they will be called "origin" by default. I personally like to rename it to "official" so I know exactly with which branch I'm working on, for that I use: `git remote rename origin official`.

Ok so, imagine KnowledgeHub is a public repository, protected against commits from anyone else, by cloning it we can develop locally and commit changes, but we can not send these commits to the official repository. We have to send it somewhere in GitHub first and them create a Pull Request to the official, for that we can use forks. Forks in GitHub are "clones" of a repository, stored under other user spaces. Each user in GitHub can fork any public repository, when they do that, the fork is then under the user's control.

So I fork KnowledgeHub, now I have an exact copy of it under  my user, I can do whatever I want on this repository, this won't change the official one. Just to keep it clear, in this structure there's 3 repositories, 2 remotes (official and the fork) and a local.

Ok, so now, since I'm the owner of the forked KnowledgeHub, I can freely push code to it. But before that, I have to add it as a remote of my local repository, for that I use:
```
git remote add my_fork https://github.com/<my-user>/KnowledgeHub.git
```

After that, in order to fetch this repository information I can use `git fetch ,y_fork`. Since both my fork and the official repository have the same branches and histories, I can push my commits to my fork and no conflicts will be generated:
```
git push my_fork master
```

For the push command, you have to define to where you want to push, "where" is the combination of a remote repository and a branch, in this case we are sending our commits to repository "my_fork" and branch "master".

For better organization you can send your commits to new branches in your fork, giving it more meaningful names, for example `hotfix/login_form_email_validation`, naming branches according to what changes they are implementing is a good way to easily remember what a specific branch is trying to accomplish. After we push our code to our forked repository, we can easily open a pull request through the GitHub interface. 


## Updating our forks

When code enters the official repository, they are not sent to our fork automatically (nor our local repository), in order to update our fork with the changes from the official, we have to pull them locally and then push them to our fork, this flow will look like this:
```sh
git fetch official # Fetches changes from official
git checkout -b master -t remotes/official/master # Creates a new branch as a copy of the branch we want to send to our fork repository
git push my_fork master # Pushes the new code to our repository
```

If you already have a "master" branch locally, you can create a new branch using another name and push it instead, to send a local branch to a remote branch with a different name, you will have to specify it better:
```
git push my_fork <local-branch-name>:<remote-branch-name>
```

 Through time, your local repository can become a mess, full of unused branches, so clean them often. If your current master branch has nothing that you want to keep, you can simply overwrite it with the contents of the remote official using:
```sh
# In master, remotes fetched
git reset --hard remotes/official/master
# Send to our fork...
```

If the official repository has changes that make the history you have locally incompatible, you will face a "rejection error", because the history of your local repository didn't match the history of the remote, so it's impossible to send your code there, if you want to force your changes to overwrite the remote you can use `-f` in your push command.