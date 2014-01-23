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
* Add remote tracking branch  
```
  git checkout -t <origin>/<remote branch>  
```
* Delete your remote tracking branch  
```
  git branch -d -r <origin>/<remote branch>  
```
* Fetch changes from upstream and push to private repository  
```
  git pull --ff-only upstream master  
  git push <origin>  
```
* Reset working copy to remote branch (here origin/master)  
```
  git reset --hard origin/master  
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