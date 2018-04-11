TOC

0. [Git configuration](https://github.com/sriramab/gym/wiki/GIT-Commands#git-configuration)
1. [Git Workflow](https://github.com/sriramab/gym/wiki/GIT-Commands#git-workflow-in-5-steps)
2. [Git Branch commands](https://github.com/sriramab/gym/wiki/GIT-Commands#git-branch-commands)
3. [Useful commands](https://github.com/sriramab/gym/wiki/GIT-Commands#useful-commands)
4. [Fetch or Pull](https://github.com/sriramab/gym/wiki/GIT-Commands#fetch-or-pull)
5. [Managing Conflicts](https://github.com/sriramab/gym/wiki/GIT-Commands#managing-conflicts)
6. [Correcting mistakes](https://github.com/sriramab/gym/wiki/GIT-Commands#managing-conflicts)
7. [updating forked repositories](https://github.com/sriramab/gym/wiki/GIT-Commands#updating-forks)
8. [handling vim](https://github.com/sriramab/gym/wiki/GIT-Commands#handling-vim)
9. [merging](https://github.com/sriramab/gym/wiki/GIT-Commands#merging)
10. [.gitignore](https://github.com/sriramab/gym/wiki/GIT-Commands#ignore)
11. [Remove](https://github.com/sriramab/gym/wiki/GIT-Commands#remove)
12. [Tags](https://github.com/sriramab/gym/wiki/GIT-Commands#tags)
13. [Delete branch](https://github.com/sriramab/gym/wiki/GIT-Commands#delete)
13. [Stash](https://github.com/sriramab/gym/wiki/GIT-Commands#stash)
# git configuration

```
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

# Git Workflow in 5 steps


In short: create repo -> add -> commit -> pull -> (resolve conflicts) -> push




### Step 1: If you started/ created your repo first on GitHub, bring it to your computer by cloning:

to clone a github repo

> `git clone webaddress.git`

                                          OR

### Step 1: If you started/ created your repo first on your computer, send it to github by adding a remote:

to add a repo to github

> `git remote add origin webaddress.git`


### Step 2: add your changes or new files


to add a file to your local git repo, see useful commands also

> ` git add fileName`

to add a folder to your local git repo

> ` git add folderName`

to add all files and all changes in current directory to local git repo (local = your computer) 

> ` git add -A `

to add all files and all changes in current directory and sub-directories to local git repo (local = your computer) 

> ` git add . `

### Step 3: commit your changes : it means your are sure to share your model to GitHub, but not sending to GitHub yet

to commit to local git repo

> ` git commit -m " message" `


### Step 4: pull latest from github before you push. This downloads changes AND also merges into your current branch

> ` git pull origin branchName ` 

### Step 4.5 Resolve conflicts 
At this point you may have conflicts, it will be reported to you. resolve them (= meaning make corrections ). Then you "again" do add -> commit ->  push (see step 5 for push)


### Step 5: push your commit to GitHub (now you are sending to GitHub)

to push: origin refers to remote github repo, then followed by your branch on github 

> ` git push origin your_github_branchName`

current active branch will be pushed to remote branch of same name, example:

> ` git push origin srirama ` where srirama is a branch on github repo


# Useful commands

to use specific add commands 

> `git add -A` stages All

> `git add .` stages new and modified, without deleted

> `git add -u` stages modified and deleted, without new 

to quit a long list 

> `q`

to find out what is status of the files and the repository in general

> `git status` 

to get a list of changes made 

> `git log`

to see all branches on remote repo ( = github repo)

> ` git branch -r`

to see all branches on your local repo ( = your computer repo )

> ` git branch -a`

to (download) checkout all branches on the remote repo

> ` git fetch origin `

to (download) checkout a specific branch from remote repo to active branch

> ` git fetch origin branch-name`

if you do not have the (same_name) branch in your local repo, then first fetch from remote remote_branch to your local_branch (this local_branch will be created) using the following command 

> ` git fetch remote remote_branch:local_branch`

then use checkout to bring from remote_branch to local_branch of the same name (preferably)

> ` git checkout local_branch`

> `git push REMOTE --all`

---
# fetch or pull?

`pull = fetch + merge `

where: 

`fetch` = creates a ghost image/ mirror-copy of your online repo on your computer, your working-copy is not affected. 

`merge` = gets differences from online-image or local ghost-image. Puts them into your working-copy. Working-copy is affected. you get conflicts if any. 

---
## getting a single file from repo_branch or local_branch into your "active" branch

to get a specific file from another *(remote)* branch, 
the -- means: what follows is a file and not a folder

> ` git checkout origin/source_branch -- path/to/fileName.extension`

to get a specific file from another branch "locally":

> ` git checkout branchName --  path/to/fileName.extension`

---
# Git Branch commands

to rename an active branch (also called working-branch)

> git branch -m new-name

to rename non-active branch

> git branch -m oldNname newName

delete a branch on remote, and push a new local branch

> git push origin :old-name new-name

send a local branch to remote on github

> git push -u origin local_branch_name

# Managing Conflicts

[Excellent discussion](http://stackoverflow.com/questions/161813/how-to-resolve-merge-conflicts-in-git)

If you have to pull from a remote and you get conflicts or locally modified files, but you still want to pull... use `git stash` and then `pull` and then `git stash pop`. `stash` puts modifications into a temporary buffer. Then you pull. then `git stash pop` puts modifications from temporary buffer back to your branch. You may have to manage the conflicts.

## Configure a visual tool to manage conflicts

[difftool](http://twobitlabs.com/2011/08/install-diffmerge-git-mac-os-x/)

# Correcting Mistakes

## have you added a file by mistake ?

you can undo "git add" of one file by 

> git reset <fileName.ext>

you can undo "git add" of all files by 

> git reset 

## did you make mistakes with your commit?

follow this [excellent discussion](https://stackoverflow.com/questions/927358/how-to-undo-last-commits-in-git)

# Updating Forks

## Did you fork a repo and original repo is updated?

1. Clone your fork:

```git clone git@github.com:YOUR-USERNAME/YOUR-FORKED-REPO.git```

2. Add remote from original repository in your forked repository:

```git
cd into/cloned/fork-repo
git remote add upstream git://github.com/ORIGINAL-DEV-USERNAME/REPO-YOU-FORKED-FROM.git
git fetch upstream
```
3. Updating your fork from original repo to keep up with their changes:

```git pull upstream master```

# Handling Vim

Did you accidentally get into vim editor and don't know how to exit?

```
press "i"
write your merge message.
press "esc"
write ":wq"
then press enter
```


# Merging

Merging via command line
If you do not want to use the merge button or an automatic merge cannot be performed, you can perform a manual merge on the command line.
 

Step 1: From your project repository, bring in the changes and test.

```git
git fetch origin
git checkout -b srirama origin/srirama
git merge master
```
Step 2: Merge the changes and update on GitHub.

```
git checkout master
git merge --no-ff srirama
git push origin master
```

# ignore


# remove

### remove from system
```
rm path/filename.extension
```

### remove from git and not from system

```
git rm path/filename.extension
```

### removed from system but still in git tree, update your complete git tree

```
git add -u .
```

### remove from cache

If you have already 'mistakenly' committed a file and it keeps showing you the file with a modified status, use the following command to remove it from the cache.

```
git rm --cached fileName.extension
```
# tags

```git

git tag // list all tags

git tag v1 // give a tag name tag-name

git tag -a v1 -m "first tag" //tag-name annotated 



git push origin v1 // push with a tag-name

git tag --delete v1  // delete based on tag-name

git checkout -b <branch name> <tag-name> // this will create a branch from that tagged state

git tag <tag-name> <commit reference 7 digits> // this will add a tag to that  previous commit
```

# delete

```
$ git push -d <remote_name> <branch_name>
$ git branch -d <branch_name>
```
# stash

to keep in a buffer temporarily, latest stash is always index {0}, *stash can be transferred across branches*.

```
$ git stash save "name the buffer like you would for a commit" 
$ git stash list
```

to get back buffer - apply - this keeps the stash in memory
```
$ git stash apply stash@{0}
```

to get back buffer - pop - this bring the stash and deletes the stash from memory
```
$ git stash pop stash@{0}
```

to remove these buffer
```
$ git stash drop stash@{0}
```

to remove all stashes at once
```
$ git stash clear
```


