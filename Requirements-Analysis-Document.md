# Requirements Analysis Document - COMP496 – Fall 2018
# Bowling App

***

## Team Members:
D'Ante Barnes
Charles Carrington
Matthew Trotter

## Faculty Advisor:
Prof. Sullivan





## Introduction
### Purpose 
This app gives users the ability to organize/administer 3-man bowling teams and facilitate games or tournaments. 
## Scope
The application targets groups of bowlers that meet semi-regularly and desire a management system. We aim to make this app easily accessible and available in both offline and online modes. 
## Objectives
This application is intended to manage large numbers of people by automatically organizing them into teams that can be edited on the fly. 
## Definitions, acronyms, and abbreviations
	LANE: The game's playing surface. 
	OPEN BOWLING: Non-league bowling for fun or practice. 
	STRIKE : A knockdown of all ten pins with the first delivery. 
	SPARE: A two-ball knockdown of all the pins in a frame. 
	GUTTER BALL: A ball that rolls into the gutter before hitting a target. 
	FRAME: Refers to the squares which indicate one tenth of a game. 
## References
	https://www.bowling.com/article_bowling_term_glossary.aspx
	https://www.pba.com/Resources/BowlingLingo
## Overview
When organizing a large bowling group it can take a lot of time to randomly select teams, create a list of current teams and then gather all of the scores for all of the teams between every game. This app will automate these time-consuming tasks to spend more time bowling.
Current System

## Random Team Generation
Currently teams are generated manually from the participants present through a few different means, like drawing numbers or drawing cards and teaming up people who have the same number or card. This is done after every game.
Team Tracking and Score Tracking
Currently teams are written on paper or entered into an excel spreadsheet. After the game, someone from each lane will tell the person entering scores the name and score of each person from their lane. This is done after each game.
## Proposed System
### Overview
The bowling app will be available on Android and iPhone. It will be connected to a database to allow user login and store information about the games created by the user and information about the bowlers created by the user.
The app will open to a login page. The login credentials are then verified on the database. If a match is made, then the user will be brought to the bowler’s page where they can choose from a list of all bowlers created by the user. The user will select which bowlers are present that day and will then choose to generate teams from the present bowlers selected. The user may also add new bowlers to the list through an 'add bowler' button.
After the user generates teams, the app will automatically create teams that are the most equally balanced (i.e. Only one max handicap player per team) along with an area to enter scores for each individual. After the game, the individuals will tell the user the score to enter for each individual. After all scores have been entered, the user will submit the game scores and the app will return the winning team for that game. (need some notification to the user that handicap pins will be calculated after game is submitted.)
## Functional Requirements (“shall lists”)
The app shall be available on Android and iPhone
The app shall require authentication for user access
The app shall track added bowlers for each user
The app shall randomly generate fair teams based on handicap and average score
The app shall return team with best score for each game

## Functional Requirements (“may lists”)
The app may allow bowlers to enter their own score and update score on the admin app
The app may be functional offline as well as online
The app may support generation of teams of two or three
Nonfunctional Requirements
## Usability
As long as the user has an Android or iPhone phone, they should be able to download and access the app. We want to create an app that is as straightforward as possible for accessibility to someone who has no experience using mobile apps.
## Reliability
The app is currently only available online, so reliability will depend on internet connection and database connection.
## Performance
There are no intensive processes being done, except for cases in very large groups, so performance should not be an issue.
## Supportability
We will develop the app to be supported on Android and iPhone.
## Implementation
The app will be created using Ionic Framework, which allows for UI and database integration.
## Interface
We will create an interface that is intuitive and clearly labeled to keep usability for less experienced app users to pick up and enjoy the app.
## Packaging
It will be a mobile app, available on the app store for iPhone or Google play store for Android
Legal
## System Models
## Scenarios
### Scenario 1: 
* User creates account
* User downloads and runs app
* User clicks on register button on the login page
* User will enter username/email and a password
* New User entity is created in the User collection with this username/email and password
### Scenario 2: 
* User login
* User enters username/email and password
* Database is checked for username/email and password combination
* If found, will log user in and send user to list of bowlers

### Scenario 3: 
* User adds Bowler
* User will click 'add Bowler' button on the user bowlers list
* User will enter Bowler name, gender and handicap level (A, B or C)
* User will select create Bowler button after information has been entered
* App will check that all data fields have been filled in
* New Bowler entity will be created with the data from the add Bowler form
* The user will be returned to the updated bowler list
### Scenario 4: 
* User creates game
* The user will select all present bowlers from the bowlers list
* The user will click 'create games' button
* The app will create fair teams based on handicap and average score
* The user will be sent to the team’s page displaying all bowlers and their team as well as an area to enter the score for each bowler
### Scenario 5: 
* User submits games
* After the user has entered all the scores for each individual, the user will press the 'submit games' button
* The app will calculate which team had the highest score and send the user to the results page, which will display the teams in order of highest to lowest score.
* The app will return the user to the bowler list to change present bowlers

## Use Case Model

## Glossary