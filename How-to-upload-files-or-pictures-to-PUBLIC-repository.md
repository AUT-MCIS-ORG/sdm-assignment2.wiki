# Here are the steps:
1. Open your terminal on your mac or linux, 
2. Change your directory if you like with command "cd ~" 
3. Run command: **git clone https://github.com/AUT-MCIS-ORG/public**
4. Verify there is a new directory called **public** under current directory
5. Copy any files to this directory with your File Browser, or use command: **cp ~/your.dir/abc.jpg ~/your.public.dir/**
6. Commit these changes to your local git repo with command: **git add .; git commit -m "Mao Chuan Li added a few pictures for blar blar"**
7. Upload your changes to github server with command: **git push**
8. DONE

# Problems you may encounter
* Your local repository's branch is behind github remote branch. So when you commit using **git push**, it will stop you like  
    `
    ZhangtekiMacBook-Air:public maochuanli$ git push 
    To git@github.com:AUT-MCIS-ORG/public.git
     ! [rejected]        master -> master (fetch first)
    error: failed to push some refs to 'git@github.com:AUT-MCIS-ORG/public.git'
    ` 
     * **SOLUTION** to run command **git pull** to synchronise local repo with remote repo, and then try **git push**, or Ping Mao Chuan Li

1. ddd
ddd