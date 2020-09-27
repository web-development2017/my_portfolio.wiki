# Add Portfolio To GitHub
1. Create a repository called `my_portfolio`.
2. Create a branch called `portfolio_00`.
3. In the terminal navigate to the folder that contains the files for your project.
4. Switch from the `master` branch to the `portfolio_00` branch: `git checkout portfolio_00`.
5. Reinitialize an existing repository `git init`.
6. Update the index using the current content found in the working tree, to prepare the content staged for the next commit: `git add *`.
7. Save your changes to the local repository: `git commit -m "initial commit from local repo"`.
8. Add a new remote connection to our local repository: `git remote add origin https://github.com/web-development2017/my_portfolio.git`.
9. Upload the local repository content to the remote repository: `git push -f origin portfolio_00`
