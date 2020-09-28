# Add Portfolio To GitHub
1. Create a repository called `my_portfolio`.
2. In the terminal navigate to the folder that contains the files for your project.
3. Add a new remote connection to your local repository: `git remote add origin https://github.com/web-development2017/my_portfolio.git`
4. Update the index using the current content found in the working tree, to prepare all the content staged for the next commit: `git add *`.
5. Save your changes to the local repository: `git commit -m "initial commit from local repo"`.
6. Upload the local repository content to the remote repository: `git push -u origin master`

[Open a Pull Request & Merge a Pull Request](https://guides.github.com/activities/hello-world/#pr)

## Create a new repository on the command line 
```git
git init
git add README.md
git commit -m "first commit"
git branch -M master
git remote add origin https://github.com/web-development2017/my_portfolio.git
git push -u origin master
```
                
## Push an existing repository from the command line
> This is for when you already have a local copy of your project
```git
git remote add origin https://github.com/web-development2017/my_portfolio.git
git branch -M master
git push -u origin master
```
