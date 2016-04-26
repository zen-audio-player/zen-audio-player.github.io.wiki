# Contributions

### General Flow

This is the general flow of what happens for a contribution, as completed by the hypothetical developer X.

0. X picks something to change (looking at our issues list, or their own set of changes).
0. X forks the repo
0. X makes changes in their fork
0. X submits a pull request
0. X receives feedback, likely from @shakeelmohamed
0. @shakeelmohamed merges the pull request
0. @shakeelmohamed adds X to the `contributors` group.

### Syncing  

This issue arises when the `master` branch of the upstream repository has been changed (i.e. new commits added) since you checked out a development branch. It can be resolved in the following manner -  
  
0. Click on the **command line instructions**  as shown in the image above. The instructions are also explained below.  
0. Navigate to the current working directory of your working project on the command line. 
0. Run `git remote` to determine the remote name, if you have multiple remotes configured, you can run `git remote` -v to also see the URLs associated with each remote. The remote you want will have a URL containing `github.com/zen-audio-player/zen-audio-player.github.io`.  
0. Use `git fetch upstream` to fetch the branches and their respective commits from the upstream repository and store them locally. Commits to the upstream `master` branch are stored in a local branch `upstream/master`.  
0. Check out your branch using `git checkout <your-branchname>`.  
0. Merge the changes from upstream/master into your branch using `git merge upstream/master`. This syncs your branch with the upstream repository, without losing your local changes.  
0. Now you can again push your local changes using `git push origin <your-branchname>`.

### Issues & Bug Reports

If you're seeing some unexpected behavior, please create an [issue on GitHub](https://github.com/zen-audio-player/zen-audio-player.github.io/issues) with the following information:

0. A screenshot
0. Browser
0. Browser version
0. Operating System