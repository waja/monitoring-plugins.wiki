* Create branch
```
  git branch <name>  
  git checkout <name>
```
* Edit your stuff
* Commit your changes
```
  git commit <files>
```
* Push changes and delete local branch
```
  git checkout master
  git push <origin> <branch>
  git branch -D <branch>
```
* Fetch changes from upstream and push to private repository
```
  git pull --ff-only upstream master
  git push <origin>
```
* Search for earliest tag containing a commit
```
  git describe --contains <blob>
```
* Search for strings
```
  git log -S<string> <files>
```
* multiple remotes  
http://deanclatworthy.com/2013/01/how-to-avoid-relying-on-github-mirror-your-repository/