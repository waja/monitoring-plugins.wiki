* Create branch  

 ```git
  git branch <name>  
  git checkout <name>  
 ```
* Edit your stuff  
* Commit your changes 
 
 ```git
  git commit <files>  
 ```
* Push changes and delete local branch  

 ```git
  git checkout master  
  git push <origin> <branch>  
  git branch -D <branch>  
 ```
* Add remote tracking branch  

 ```git
  git checkout -t <origin>/<remote branch>  
 ```
* Delete your remote tracking branch  

 ```git
  git branch -d -r <origin>/<remote branch>  
 ```
* Get rid of remote merged branches

 ```git
  git branch --merged | awk '{print $1}' | xargs git branch -d
 ```
* Purge non existing upstream branches

 ```git
  git fetch -p <origin>
 ```
* Fetch changes from upstream and push to private repository  

 ```git
  git pull --ff-only upstream master  
  git push <origin>  
 ```
* Reset working copy to remote branch (here origin/master)  

 ```git
  git reset --hard origin/master  
 ```
* Search for earliest tag containing a commit  

 ```git
  git describe --contains <blob>  
 ```
* Search for strings  

 ```git
  git log -S<string> <files>  
 ```
* Cloning specific branch into dir

 ```
  git clone user@git-server:project_name.git -b branch_name /some/folder
 ```
* [Merge PR](https://gist.github.com/piscisaureus/3342247) (and adjusting it)
```git
git merge --no-ff pr/1234
vi foo.bar
git commit --amend -a -v
```
* Handling patches / merge from other remote (git-apply function)

 ```git
  git cherry-pick -x <blob>
  git format-patch -o /tmp/ -1
  cat foo.patch | git am
 ```
 [Git cherry-pick from another repository](https://coderwall.com/p/sgpksw)  
 [Patch-Workflows: git format-patch, git apply-patch, git am](http://www.ralfebert.de/git/patches/)
* Reword/edit commits

 ```git
 git rebase -i ${commit}~1
 ```
* multiple remotes   
http://deanclatworthy.com/2013/01/how-to-avoid-relying-on-github-mirror-your-repository/