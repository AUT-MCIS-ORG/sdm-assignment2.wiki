# Welcome to the SDM SERLER Project - Alpha Team's Wiki
In this page, we listed all relevant materials generated in the process of development of SERLER application

# Current Sprint Burndown Chart
https://docs.google.com/spreadsheets/d/1Svn_vg_LsR_JiSNcve9GZPzmbfnVvi0wCQ7MP78zzBM/edit#gid=0

# Product and Sprint Backlog Management in Trello
https://trello.com/b/us2lSCeq/sdm-project-team-alpha

# The github repository link
https://github.com/AUT-MCIS-ORG/sdm-assignment2

# The defects managed in github.com
https://github.com/AUT-MCIS-ORG/sdm-assignment2/issues

# The Coding Standard
https://github.com/AUT-MCIS-ORG/sdm-assignment2/wiki/JS-code-standard-in-Serler

# The Travis CI server
https://travis-ci.org/

# The SERLER application deployed in Heroku cloud
https://serler.herokuapp.com


# Sprint 1
![](https://github.com/AUT-MCIS-ORG/public/blob/master/Burndown.Charts/sprint1.snapshot.JPG?raw=true)
## Week1
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Sprint Planning Meeting + Planning Poker Sizing* | 2015.09.14 | [planning + poker game](https://drive.google.com/folderview?id=0BzeiIEOTpU2DTEhjSkNRNVFmZ3M&usp=sharing) | hosted on 7th floor in WT building after SDM class 
*Daily Standup Meetings*| daily | [All sprint daily standup meetings](https://github.com/AUT-MCIS-ORG/sdm-assignment2/wiki/Sprint-1-Standup-Meetings) | daily meeting in the morning on Facebook Messenger
*Sprint Pair Programming* | 2015.09.23| [pictures ](https://github.com/AUT-MCIS-ORG/public/tree/master/Pair-Programm-09-23) | at Mao's home, the pair programming was efficient, especially in communication. The development environment of Zhe's was setup quickly, which helped speed up the development progress greatly. But the coding of Javascript/jQuery was totally a maze to Mao, who doesn't know about Frontend programming. Also to meet together, Zhe had to drive 30 minutes for this meeting. 
*Mockup Pages* |2015.08.15 | [mockup v4](https://github.com/AUT-MCIS-ORG/public/blob/master/Alpha%20Assets/serler.search.V4.pdf) | first version, need updates with more features requested by PO
## Week2 
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Standup Meeting after class* | 2015.9.21 |  [monday standup face2face meeting](https://drive.google.com/open?id=0B3QW0658qRY-OUtFS0lENzlhcms)| this time we did NOT stand up, in reflection, this was a mistake, and it really exceeded 15 minutes, maybe it last more than 30 minutes 
*Sprint Review Meeting* | 2015.09.24 | reserved with PO and Jim on 2015.09.24 5:00pm| unfortunately we did not record this meeting, but the feedback from Jim is very helpful for us to improve our development process
*Sprint Retrospective Meeting* |2015.09.25 | [retrospective of sprint 1](https://drive.google.com/open?id=0B3QW0658qRY-S3UyNUVFU1Z4TkE) |The reflection on the past 2 weeks are very helpful for team construction. We all talked about the problems happened and came up a team contract to further improve the development process. Everyone has agreed on them. 

##Daily Standup meeting
# 2015.09.15

  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* | had a planning meeting with whole team yesterday, sprint 1 backlog is set up | I will look into rspec and cucumber tutorial today to see how the test cases could be run inside rails, also i will prepare a rest service for wangzhe for ajax call to create the dynamic dropbox | None
*Eric* |  I attend the plan meeting yesterday. My task is to create database diagram before Saturday. | I will read all the user stories today and find a tool to draw the database diagram. | None
*Eva* | had planning meeting | I may start working on writing scenario on Thursday | The assignments of other papers hinder me
*Jiayang* | had a planning meeting | My task is priotizing the user stories and choose them into sprint backlog and determining that how many story points for the first sprint. | None
*Allen* | I got familiar with JavaScript. | I will continue to do it and Ajax | None
*Jeffery* | Had a planning meeting | I will watch tutorial video about Rspec and set up the environment today | None

# 2015.09.16
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |finished the authentication functionality for serler |will create the rest service today for Zhe | None
*Eric*|draft database diagram to mao and get feedback from him |today I will modify it | None 
*Eva* |None |will create 2 cucumber test cases for authentication | None 
*Jiayang*| None | None | None 
*Allen*| None| None | None
*Jeffery*|RSpec Study |will continue study | None 

# 2015.09.17
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |created a few wiki pages to organize evidences |will create the SearchFields Model and the REST service | None 
*Eric*| had a discussion with Mao about web page design/development process |Today I will do a graphic design of the logo and page to demo the final style of the site | None 
*Eva* |none |will upload the planning video file to github/google drive (400mb) | None 
*Jiayang*| | | 
*Allen*| | | 
*Jeffery*| prepared test for AI class | continue study RSpec | None 

# 2015.09.18
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday I created a rest service for listing all the search conditions. Wang zhe can try consume it with ajax code |Today I will migrate the default test framework from test:unit to rspec in our project | none
*Eric*|yesterday, the graphics design process is slowe than I expected |hopefully I can finish it today | None
*Eva* |yesterday, I explored to create multiple cucumber scenario with different steps, means I learn the further information of cucumber | continue creating scenarios | None 
*Jiayang*| | | 
*Allen*| | | 
*Jeffery*| | |  

# 2015.09.21
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
Video | Time: 12:30pm after class  | Venue: 7th floor in WT building | https://drive.google.com/drive/folders/0B3QW0658qRY-Z3Jscm1TZnhjYVE
*Mao* | enabled the cucumber and rspec test framework in our rails project| I will review the project status and reply back to Paul for what commitment we will deliver | Progress is not good as expected.  
*Eric*| Finished several pages|I will finish most of the html | None
*Eva* |Tried multiple scenarios | I will work out Login page scenario| Put the scripts in Ruby/Rails 
*Jiayang*|Finished all the user story | I will collect stand-up meeting material | None
*Allen*| Solve Ajax and JQuery technical issue.| I will solve new front-end technical issues | I can't go though all the queries. I spent a lot of time on setting JVM env.  
*Jeffery*| learnt to set up the RSpec env | I will write one RSpec case | None 

# 2015.09.22
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |yesterday I started to list all system links, and the related controllers and actions for SERLER  |I am continuing to do that, and creating the dummy web pages | we are behind schedule, we need be hurry to prepare Thursday review
*Eric*|I finished the html of login and welcome page  |today I will do the search results page |No Issues
*Eva* | I have finished four cucumber scenario yesterday  | I will try to setting headless testing today | I don't know whether I can finish the headless testing and whether I can make the testing run on the server
*Jiayang*|Yesterday I had a look of our project mock up with Mao to identify some changes |Today I gonna update the standup meeting | None 
*Allen*|Yesterday I addressed technical issues about send Ajax request based on jquery and list json data by jquery |Today, I plan to do the test integrate into the rest service, and to address the potential issues.  |My issues: I need HTML search pages. 
*Jeffery*| | | 

# 2015.09.23
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday I created all the dummy web pages and url links for the search module, and also I merged the beautiful HTML codes from Xiao yu to our project. Then I deployed it to serler.herokuapp.com |Today, I am pair programming with Zhe to develop the search home page to prepare the demo to Jim tomorrow afternoon | None
*Eric*|Yesterday, I finished the research results page  |today I will modify the color as required | No other issue
*Eva* |I have finished setting headless testing  |I will try to run them on server | none
*Jiayang*| Yesterday I haven't done much|But today Im gonna collect stand up meeting records and do a few modification on project mock up | None
*Allen*|Yesterday I finished task of front-end development |Today, I'm going to study list tools based on jquery | No issues so far
*Jeffery*| | | 

# 2015.09.24
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |  I paired programming with Zhe yesterday to set up the development env for Zhe, and watched him programming the front end search web page.|Today, I am updating the search result web page with the css styles  from xiaoyu. Later this afternoon, review with Jim/PO | No issue if we don't have issue with Jim this afternoon
*Eric*| | | 
*Eva* | yesterday, I worked on some other things, so no effort spent on SDM|Today, I will attend review meeting | No issues
*Jiayang*| Yesterday, I updated wiki pages with everyone's standup meeting status|Today I will work on updating mock up  | Issues with mock up import from Mao's version
*Allen*| Yesterday, I finish the task of sprint 1 in the front-end part. And conducted pair programming with MaoChuang.|Today, I'm going to write JS code standard, and some public resource for the team. In addition, study the list tools based on jquery.| No issues
*Jeffery*|Development environment has been set up |Still learning ruby and rspec. | No issues

# 2015.09.25
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday, none just had a review meeting |today had the retrospective meeting | No issue
*Eric*| | | 
*Eva* |Yesterday, I created a cucumber scenario for search |Today, I attend retrospective meeting and I will continue to write cucumber scenario | No issue
*Jiayang*|Yesterday, I modified our project mockup and upload it to wiki as version2.0|Today I'm going to do a few more changes for our mockup due to updated requirements and create a facebook group page |No issues
*Allen*|Yesterday, I learned and studied the list tools based on jquery |Today, I'll try to implement Product owner's requirements on review meeting | No issues so far
*Jeffery*|Learning Ruby and Rspec |Try to implement testing on our project later on | No issues

# Sprint 2
![](https://github.com/AUT-MCIS-ORG/public/blob/master/Burndown.Charts/sprint2.snapshot.JPG?raw=true)
## Week1
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Sprint Planning Meeting* | 2015.09.28 | [planning meeting](https://drive.google.com/open?id=0B3QW0658qRY-bEpENDNxMVQxcDA)| hosted on 7th floor in WT building after SDM class 
*Daily Standup Meetings*| daily | [sprint 2 all daily standup meetings](https://github.com/AUT-MCIS-ORG/sdm-assignment2/wiki/Sprint-2-Standup-Meetings) | daily meeting in the morning on Facebook Messenger

## Week2 
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Standup Meeting after class* | 2015.10.05 | [face2face stand up meeting](https://drive.google.com/open?id=0B3QW0658qRY-QUYyYkRvOGpQWmc)| this time we did STAND UP and answered the 3 questions 
*Sprint Review Meeting* | 2015.10.08 | [review with Jim & Paul](https://drive.google.com/folderview?id=0BzeiIEOTpU2DZTNKTnB6SmFFODg&usp=drive_web)| Both Jim and Paul see satisfied with current development process and progress. A few suggestions from Paul are recorded, which will be addressed and replied to Paul by next Monday 
*Sprint Retrospective Meeting* | 2015.10.08 after review meetinig | [sprint2 retrospective](https://drive.google.com/folderview?id=0B3QW0658qRY-aG1LZXpiUThZMjQ&usp=sharing)|Good：Agile is implement better, for example, everyone involved better in this project and the communication among team members are better.Team contract helps team member commit to the team.  Bad: Git is difficult to use Underestimate the difficulty and effort of the tasks , lead to low progress of the projects Evidence do not be organised properly; More manual testing needed  
*Sprint Pair Program* | 2015.10.08 | [sprint2 Pair Programming](https://drive.google.com/folderview?id=0BzeiIEOTpU2DQlNTOXF2NVlrMTA&usp=drive_web) | git usage is a barrier for all developers, who have no git usage experiences before. The pair programming is mainly to demonstrate how to collaborate using the git tool, and discuss how to beautify the web pages. For changing the UI style, sitting together is really efficient 

## Daily Standup meeting

# 2015.09.28
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Last friday, we hosted the retrospective meeting, and came up with a team contract agreed by everyone. |Today, we will start the sprint2, so will have the planning meeting. |No Issues
*Eric*| Last Friday, I change the colour of the application to green and push it to Github, | Today, I will update the Database Diagram.| No issues
*Eva* | I did nothing yesterday | I will attend scrum plan meeting today|No issues
*Jiayang*|Yesterday, I have updated project mockup into version 3 and uploaded on wiki.  No issues. | today, I am gonna have scrum meeting and learn something about Rspec.| No issues.
*Allen*|Yesterday, I studied techniques about how to address requirements of PO.  | Today, I attend scrum plan meeting about sprint2 and continue to study relative techniques.| No issues
*Jeffery*| I was studying Rspec on weekends.|I will implement tests on the tasks for sprint 2 recently. | No issues

# 2015.09.29
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday I created team contract, team structure, sprint goal and done criteria in trello board, sent a mail to PO to inform him our dev plan for sprint2 |oday, i will discuss mockup design with Jiayang Yao | No issue
*Eric*| Yesterday, I'v attended the sprint planning meeting for sprint 2. |Today, I will fix some css error and write the search conditions. | I have an issue with the logo.
*Eva* | I have attended scrum plan meeting yesterday.|I will create two new cucumber scenario and put them on github. | No issues
*Jiayang*| Yesterday, I've attended the scrum meeting for sprint 2.|oday, I am gonna keep update the mockup as scrum master requested. | Issues with understanding of requirements for mockup.
*Allen*| Yesterday, I studied jQuery techniques and related techniques for list tool, and attended the sprint planning meeting for sprint 2. | oday, I will do some improvements from PO's requirements|  No issues so far.
*Jeffery*|Yesterday, scrum team members and I had sprint planning meeting together. | Today I will implement Rspec teating on our project| No issue

# 2015.09.30
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday discussed mockup design with Jiayang Yao, also received feedback from Paul, |today i will discuss with u all to see how to meet Paul's new requirements, | No issue
*Eric*| Yesterday, I fixed the css bugs| oday, I will modify the login buttons so that they are more obvious to users.| No issues
*Eva* |Yesterday, I have finished two cucumber scenario | Today, I will executing all the existing scenarios and upload the passed scenario to Github| None 
*Jiayang*|Yesterday, I met up with Mao and updated the mockup to version 4 | today I am gonna focus on my other assignments| No issues
*Allen*| Yesterday, I fixed the search condition pages according to PO's demand.| Today, I'll keep studying list tools and try to code new requirements| No issues
*Jeffery*||| 

# 2015.10.01
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* | None|None but on other projects | No issue
*Eric*| Yesterday, I modified the location of the "sign out" button and fixed some css bug.| Today, No plan| No other issues
*Eva* | Yesterday, I have write steps for three cucumber scenario on search function| Today, I will work on other papers| I still have no time to set the message template in Github, so I used the old format yesterday when I push my script to github.
*Jiayang*|Yesterday, I've update mockup to Version 5, |today Im gonna mainly focus on my other assignments. | No issues
*Allen*|Yesterday, I coded the sprint2 features. |Today, I will keep studying related techniques and coding for new features | No issue
*Jeffery*| Yesterday, I built up a new dev environment| Today, I will implement Rspec on our project.| 

# 2015.10.02
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* | I did nothing for SDM yesterday| I did nothing for SDM yesterday| None
*Eric*| Yesterday, I wrote the search conditions,| today, I will beautify the search page| No issues
*Eva* | I worked on other papers yesterday.| Today, I will work on other papers| No issues
*Jiayang*|Yesterday, I worked on other assignment. |oday I'm gonna continue to work on my other papers | No issues.
*Allen*| Yesterday, I coded user story No 1.|Today, I'll address the technical difficulty of no 1 | No issues
*Jeffery*| | | 
=================================
# 2015.10.05
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Last Friday, I created the Source and Evidence, and Rating 3 tables and created the REST service for rating, and querying the Source/Evidence(not complete) , today I will continue working on the search function, no issue | | 
*Eric*| Last fir day, I done and upload the search conditions, today,I will beautify the pages. |today,I will beautify the pages. | no other issue
*Eva* |Yesterday, I worked on other papers. Today, I will attend review meeting and work on other papers. | Today, I will attend review meeting and work on other papers| No Issues.
*Jiayang*|Last friday, I didn't work on this project. Today, I'm gonna have meeting and keep working on my other project. |Today, I'm gonna have meeting and keep working on my other project. | No issues.
*Allen*| Last Friday. I was trying to address the problems about search conditions display functions.  |Today, I'll keep addressing this problem. | No issues so far
*Jeffery*| Last Friday I was studying Rspec framwork.   |Today, I will do pair-programming with Mao. | No issues.

# 2015.10.06
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |  Helped fix the rspec error no issue| today will investigate the data table ui widget for displaying data| No issues
*Eric*| Yesterday, I attend the stand up meeting and beautify the search page |today, I will going to work on my other assignments too. | no other issue.
*Eva* | Yesterday, I attend weekly meeting, today in will work on other assignment. |I attended review meeting yesterday. Today I will work with other papers | Some case failed in Travis-CI but passed locally.
*Jiayang*|yesterday, we had a stand up meeting.  |Today, I am going to work on my other assignments first. | No issues. 
*Allen*|Yesterday, I did the code of search conditions.   | Today, I'll keep doing that.| No issue so far
*Jeffery*| Yesterday, I was implement Rspec testing with Mao. |Today, I will keep doing it. No issues. | No issues

# 2015.10.07
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* | Yesterday I created the data table for each search result page| , today I will continue working to parse the searching fields to create the SQL | no issue
*Eric*| Yesterday, I work on other paper No other issue.| Today, after allen upload the search page, I will beautify it. | No issues
*Eva* |Yesterday, I attend weekly meeting. | Today in will work on other assignment| No issues
*Jiayang*| Yesterday, I have done sample data collection from online library | Today, I need to work on other papper.| no issue.
*Allen*|Yesterday, I coded for search memory function. |Today, I will keep doing it . |  no issues so far 
*Jeffery*| | | 

# 2015.10.08
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Eva* | I have worked on other papers yesterday.   |Today, I will attend review meeting. | No issue.
*Eric*| | | 
*Mao* |Yesterday, I worked on the search result table creation for moderator  |today none, |  issue none
*Jiayang*| Yesterday, I have worked on other papers.  | Today I will attend our group meeting and review meeting.| No issues.
*Allen*| | | 
*Jeffery*| Yessterday, I was doing other assignment.   |Today, I will attend the sprint review meeting. | No issues.

# 2015.10.09
  | What You Did | What You Will Do | Any Blocker
--- | --- | --- |---
*Mao* |Yesterday i attended the review and retrospective meeting  | today i will take a break think abt how to work on last sprint | no issue
*Eric*|Yesterday, I attend the review meeting and retrospective meeting . |Today, I will work on other paper | no other issue
*Eva* | Yesterday, in attend review and retrospective meeting |today I will create another two cucumber scenario. | None
*Jiayang*|Yesterday, I've attend review meeting, retrospective meeting, uploaded Evidences on Wiki.  |Today, I will have a look how to organize wiki evidence nicer. | No issues. 
*Allen*| Yesterday I attended the review and retrospective meeting.  |Today, I will try to fix the bugs that pointed out by PO and testers. | No issues so far.
*Jeffery*| Yesterday, I attended the sprint review meeting. | Today, I will be doing assigent for other paper.| No issues. 

# Sprint 3
## Week1
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Sprint Planning Meeting* | 2015.10.12 | ?| hosted on 7th floor in WT building after SDM class 
*Daily Standup Meetings*| daily | [sprint 3 all standup meetings](https://github.com/AUT-MCIS-ORG/sdm-assignment2/wiki/Sprint-3-Standup-Meetings) | daily meeting in the morning on Facebook Messenger
*Sprint Pair Program* | ?| ?| ? 
## Week2 
Meeting  | Datetime | Materials | Comments
--- | --- | --- |---
*Sprint Review Meeting* | 2015.10.?? | ?| ??
*Sprint Retrospective Meeting* | | | 