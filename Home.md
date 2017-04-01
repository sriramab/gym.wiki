# Welcome to the GYM wiki!

gym stands for : **G**AMA for **Y**ou and **M**e,   

i.e., for non computer-scientists and non-programmers like **Y**ou and **M**e who are social scientists or agent-based modelling enthusiasts with some basic skills in programming.

This wiki will contain a list of how-to recipes for [GAMA](http://gama-platform.org/). These few recipes are for getting you started with GAMA in no time.The idea of this wiki is to help non computer scientists quickly develop basic skills in GAMA.

All the recipes, for now, are based on use of GAMA on a Apple macOS computer, but for the basics of GAMA it should not really matter.

GAMA comes in two versions: developer version and a standalone version. All this wiki refers only to the standalone version.

Good luck !

Note: Manuals prepared by [Benoit Gaudou](https://github.com/benoitgaudou) and GAMA Team

### TOC - Basic 10

| [Install ](https://github.com/sriramab/gym/wiki/1.-Install) |  
| [Addons and Github](https://github.com/sriramab/gym/wiki/2.-Addons-&--Github) |  
| [User Interface](https://github.com/sriramab/gym/wiki/3.-User-Interface) |  
| [Create a Project and a Model](https://github.com/sriramab/gym/wiki/4.-Create-a-Model) |  
| [Hello World](https://github.com/sriramab/gym/wiki/5.-Hello-World) |  
| [Import and export CSV files ](https://github.com/sriramab/gym/wiki/8.-Read-Write-CSV) |  
| Import and export shape files |   
| Import and export Project files |   
| [Asking Questions](https://github.com/sriramab/gym/wiki/11.-Asking-questions) |  
| [Reporting Problems](https://github.com/sriramab/gym/wiki/11.-Asking-questions) |   


### TOC - GAML 10 

❗  work in progress    
| [ Species and Agents] () |  
| [ Aspect of Species ] |  
| [Reflexes and Actions](https://github.com/sriramab/gym/wiki/6.-Reflex-Action-Train-Taxi) |  
| [self and myself](https://github.com/sriramab/gym/wiki/7.-self-and-myself) |    
| [ Display of Species and Agents ] |  
| [ Initializing Agents] |  


## TOC - Git commands


In short: create repo -> add -> commit -> pull -> (resolve conflicts) -> push




### Step 1: If you started/ created your repo first on GitHub, bring it to your computer by cloning:

to clone a github repo

> `git clone webaddress.git`

                                          OR

### Step 1: If you started/ created your repo first on your computer, send it to github by adding a remote:

to add a repo to github

> `git remote add origin webaddress.git`


### Step 2: add your changes or new files

to add a file to your local git repo

> ` git add fileName`

to add a folder to your local git repo

> ` git add folderName`

to add all files and all changes to local git repo (local = your computer) 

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


### Useful commands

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


### fetch or pull?

> `pull = fetch + merge `

where: 

`fetch` = creates a ghost image/ mirror-copy of your online repo on your computer, your working-copy is not affected. 

`merge` = gets differences from online-image or local ghost-image. Puts them into your working-copy. Working-copy is affected. you get conflicts if any. 

### getting a single file from repo_branch or local_branch into your "active" branch

to get a specific file from another *(remote)* branch, 
the -- means: what follows is a file and not a folder

> ` git checkout origin/source_branch -- path/to/fileName.extension`

to get a specific file from another branch "locally":

> ` git checkout branchName --  path/to/fileName.extension`