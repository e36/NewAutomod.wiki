Welcome to the Project A.S.K.R.E.D.D.I.T. wiki!

What is it?
Reddit has a big problem with spam, karma farming, and repost accounts, and AutoModerator is not equipped to deal with them.  Currently they are detected and dealt with manually by dedicated users, but this is very time-consuming and many accounts go unnoticed for long periods of time.  

The purpose of this project is to build a solution that can automate a lot of this work, resulting in a faster and more reliable detection of these accounts.


This solution has several components:
* Data collection - Gathering subreddit information from sources such as the Reddit API and historical dumps.  
* Data storage - Database schemas.
* Data processing and analysis - Tools that will run analysis on the gathered subreddit data.
* Core detection engine - The bulk of the logic for detecting and assigning confidence scores.
* Web front end - UI for managing the system and reviewing the results.
* Slack integration? - Possibly a nice-to-have for getting data from the system - maybe some kind of optional module.