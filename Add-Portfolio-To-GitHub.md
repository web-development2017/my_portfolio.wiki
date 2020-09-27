# Add Portfolio To GitHub
1. Create a repository called `my_portfolio`.
2. Create a branch called `portfolio_00`.
3. In the terminal navigate to the folder that contains the files for your project.
4. Add a new remote connection to our local repository: `git remote add origin https://github.com/web-development2017/my_portfolio.git`
5. Get any new information from remote repo: `git fetch`
6. Switch from the `master` branch to the `portfolio_00` branch: `git checkout portfolio_00`
7. Update the index using the current content found in the working tree, to prepare the content staged for the next commit: `git add *`.
8. Save your changes to the local repository: `git commit -m "initial commit from local repo"`.
9. Upload the local repository content to the remote repository: `git push -f origin portfolio_00`

[Open a Pull Request & Merge a Pull Request](https://guides.github.com/activities/hello-world/#pr)

Create a new repository on the command line
```git
git init
git add README.md
git commit -m "first commit"
git branch -M master
git remote add origin https://github.com/web-development2017/my_portfolio.git
git push -u origin master
```
                
Push an existing repository from the command line
```git
git remote add origin https://github.com/web-development2017/my_portfolio.git`
git branch -M master
git push -u origin master
```
