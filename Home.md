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

Daily Standup meeting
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