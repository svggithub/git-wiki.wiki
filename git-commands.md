## Display git version :
### `git version `

### `git --version` 
```shell 
git version 2.35.1.windows`
```
## Customizing your git environment:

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



# Stack DEPLOY

`aws cloudformation deploy --stack-name "$BUCKET_STACK" \
    --template-file templates/aws/cloudformation/account-buckets.yaml \
    --parameter-overrides \
        pProjectName=$PROJECT_NAME`