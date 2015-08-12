In case we have any questions about usage of github repository, I would create a FAQ wiki for the general questions. Anyone may post a question here, and answer or add comments on any question. Let's happy-code. 

1. What do I need to start working on this project? 
   A Linux/MacOSX operating system or a Linux virtual machine;
   A RVM installed(optinal)
   A ruby 2.2.0 installed, and rails 4.2.x installed locally;
   A PostgreSQL server installed locally with 2 databases named "serler_DEV_DB" and "serler_TEST_DB"
   A git utility
   A github account ( you see this message, most likely you already have)
   A heroku account and a heroku application, and a heroku PostgreSQL database

2. How do I clone this repository to my local machine? 
   CMD: "git clone git@github.com:AUT-MCIS-ORG/sdm-assignment2.git" or
   CMD: "git clone https://github.com/AUT-MCIS-ORG/sdm-assignment2.git"

3, Which branch should I work on? 
   There are one main branch called "master", which should NEVER be submitted upon!!! 
   There are also 3 branches for each of our 3 teams, which should ONLY be managed by each team's scrum master.
   Every team member should only work on your own branch, which is forked from your team's main branch. 
   All your work will be pulled by each scrum master to each team's main branch. 

4, How do I create and name my branch?
   git clone git@github.com:AUT-MCIS-ORG/sdm-assignment2.git #if you haven't
   cd sdm-assignment2 #change directory into the source code
   git checkout Alpha #if you are in team Alpha
                Beta  #if Beta
                Gamma #if Gamma
   git checkout -b aa/<your preferred name without space> #for Alpha team
                   bb/<preferred name>                    #for Beta
                   gg/<preferred name>                    #for Gamma 
                   aa/maochuan                            #for example, I am from Alpha team
   git push --set-upstream origin aa/<your name>          #to push your branch to upstream so that others can see your work
          
