Welcome to the test02 wiki!
# how to push a lcoal project that deesn't exsit on remote to the remote
1. create a new project in local.
2. create a new file in the new project.
3. commit file to the project.
* > git init
* > git add <file>
* > git commit -m 'xxx'
4. create a new project in remote that name is same to the local project.
5. copy the ssh key.
6. push local project to the remote.
* > git remote add origin master <5. ssh key>
* > git push -u origin master

# How to reset back to a version in lcoal and push to the remote?
1. find the version you need to reset use. > git log
2. reset the version in local.
* > git reset --hard <version/commit id>
3. push to the remote.
* > git push -f origin master