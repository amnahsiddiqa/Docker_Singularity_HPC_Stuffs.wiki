## Set up Git and Github 
### For Mac
Use this command to download git 👉 `brew install git`
`Git --version`
### For Linux (Ubuntu)
Use this command to download git 👉 `sudo apt-get install git`

## Create an account on GitHub and create a new repo 

https://github.com/

- create a new repo by clicking on new repo 

![Screenshot 2023-10-18 at 5 46 29 AM](https://github.com/amnahsiddiqa/Docker_Singularity_HPC_Stuffs/assets/28387956/bacf34a6-81be-4285-8dff-327bb431d509)

## Configure Git 

```
git config --global user.name "amnahsiddiqa"
git config --global user.email "amnahsiddiqa@gmail.com"
```


## Clone it 

```
mkdir projectname 

git clone <repo-url>
```


## make changes 

```
git add . 
git add filename.tsv
git commit -m "analysis for figure1"
git pull
git push 
```
## How do I revert from my current state to a snapshot made on a certain commit?


If you want to undo a commit and the all the changes made after that commit, you attach the --hard flag to your git reset command.
```
(base) ➜  test_demo2 git:(main) ✗ git reset 3bbe6d4 --hard
#HEAD is now at `sha key of commit` Initial commit
(base) ➜  test_demo2 git:(main) ✗ git reset --soft "HEAD@{1}"
(base) ➜  test_demo2 git:(main) ✗ git commit -m "Revert to 3bbe6d4 "

```



## add issues and  commits for better collaboration  

- use the number of issue to close or fix the issue or get help
- use issues to get help from somebody else 

