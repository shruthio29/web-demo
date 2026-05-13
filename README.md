steps to work on git
git init: for inilizing local repo -------> it creates logical separation within folder
git add <file_name>/ git add .( add all file)  ........>add from workspace to staging area
git commit -m "message" ..........>saves the current changes in local repository
git remote add origin <repo url>/ssh .............> connection establishment b/w local and remote repo
git remote -v ...........> verify the connection b/w them
git push origin master/main or git push origin master:main( if local and remote branches are different then use master:main) ........>push code from local to remote or save code remotly
or git push -u origin master/main ........> -u=upstream , it connects our local branch with the remote branch so git remembers where to push and pull in future. after that we can use simple commands git pull or git  push

