# Display git version :
### `git version `

### `git --version` 
```shell 
git version 2.35.1.windows`
```
# Customizing your git environment:

### `git config --list`
<details><summary>Terminal Output</summary>
<p>

 ```shell
C:\Users\venus>git config --list
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
http.sslbackend=openssl
http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
core.autocrlf=true
core.fscache=true
core.symlinks=false
pull.rebase=false
credential.helper=manager-core
credential.https://dev.azure.com.usehttppath=true
init.defaultbranch=master
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
user.name=svggithub
user.email=venuinbox@gmail.com
```

</p>
</details>

Setting Values : 
### `git config --gloabl user.name "svggithub"`
### `git config --gloabl user.email "venuinbox@gmail.com"`
# git Operations : 
* ### Creating Repository
  > git init
* ### Making Changes to Repository
  > git status , git add, git commit
* ### Parallel Development
  > git branch , git merge , git rebase
* ### Synchronizing Repositories
  > git add origin, git push, git pull

![image](https://user-images.githubusercontent.com/25331971/212449085-54511a69-c463-4669-a586-3e6472023223.png)

# git Vocabulary : 
* ### Branch
 > Indicator of divergaence from base
* ### Commit
 > Point in time snapshot of repository with changes
* ### Issue
 > Defects, Tasks, or Feature requests
* ### Organization
 > Collection fo Repositories
* ### Pull Request
 > Comparision of edits to see if teams wants to accept changes 
* ### Repository
 > Colletion of stored code

# git Internals : 
* ### Working Directory
* ### Index / Staging
* ### Repository  (Object Storage) 

* Files can be in one of two stages : ### tracked  or ### untracked


