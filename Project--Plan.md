# KU Polls Project Plan
Author: Sittanat <br>
Revised: 20 Aug 2024

# Statement of Work
The project aims to develop a web application for conducting polls and surveys tailored to the needs of the KU community, as outlined in the [Requirements](https://github.com/JaofourthsOhappy/ku-polls/wiki/Requirements). The application will be developed in Python and will be compatible with Windows, Linux, and macOS environments.

# Development Process
The application will be implemented in 4 iterations. Each iteration has a duration of one week.

At the start of each iteration, the project pland and project requirements are reviewed and updated as necessary, and an iteration plan is created. A task board and issues are used to record and track work and defects.

# Project Documents
All project-related documents, including technical specifications, are stored in the project wiki on GitHub. The key documents include:

Project documents include:

* [Project Plan](https://github.com/JaofourthsOhappy/ku-polls/wiki/Project--Plan)
* [Requirements](https://github.com/JaofourthsOhappy/ku-polls/wiki/Requirements)
* [Vision and Scope](https://github.com/JaofourthsOhappy/ku-polls/wiki/Vision-and-Scope) statement
* Iteration Plan for each iteration
* Summary of Retrospectives
* Software design documents

# Technology and Tools
1. Python programming language to implement the application.
2. Django web framework.
3. Github for source code repository, issue tracking, and automatic testing.
4. Github Wiki for project documents.
5. Github Project for backlog, task planning, and task boards iteration work management.
6. VS code for coding.
# Workflow
Each iteration follows a structured workflow:

* Monday: Review and update the Vision, Project Plan, and Requirements. Define the iteration's goal and at least one milestone in the Iteration Plan.
* Midweek: Review and revise the application design as needed for new features. Major work is outlined in the Iteration Plan and documented in the wiki.
* Daily: Define tasks in the Project Backlog on GitHub and track them using the Task Board.
* End of Week: Code is managed using GitHub Flow. A new branch is created from main at the start of the iteration, and work is committed to this branch. After testing, a Pull Request is opened for final review. Upon approval, the branch is merged into main.
* Continuous: Defects and issues are logged in the GitHub Issue Tracker, with tasks automatically linked where applicable.

# Timeline
| Iteration  | Features |
| ----------| ------------- |
|       1       |Display a list of poll questions|
|               |Visitor can select a poll and submit vote for a choice. His vote is added to the total. |
|               |Visitor can see total votes for each choice in a poll |
|               |A Poll has a start date & is visible only on and after this date |
|               |Administrator can add or modify poll questions and choices |
| 2             |A Poll has an end date. No voting allowed after the end date.|
|               |Question has methods for is_published and can_vote with unit tests.|
|               |Navigation: user can return to polls list screen from any page or view results w/o voting.|
|               |Navigation: user can go directly to poll results page from the polls index.|
|               |If user enters URL of a poll not yet published then redirect him to polls list page.|
|               |Separate sensitive configuration data from code.|
|               |Automate running of unit tests.|
|               |Add code coverage to measure how well unit tests cover our code.|
|               |Improve formatting of poll detail and poll results page. Layout things in columns.|
|3              |User must authenticate (login) in order to vote.|
|               |Unauthenticated users cannot vote, and poll detail page has a link to login page.|
|               |Each user has only one vote per poll question.|
|               |A user can change his previous vote while a poll is open.|
|               |Provide instructions for installing and running application.|
|               |Provide sample data for polls, and instructions how to import it.|
|4           |Create data fixtures for the users and polls data, so an installer can recreate the database and your polls using any database.|
|               |Anyone can read the installation guide and install the app.|
|               |Anyone can using virtual env by following the instructions.|


## Milestones
| Iteration |Milestone|
|-----------|---------|
| 1         | Application displays a list of active polls and allows voting on each poll.|
|           | Application shows total "votes" for each choice in a poll. Results are persistent across restart.|
| 2         | Ending date of a poll is enforced.|
|           | User can easily return to polls list from any page. Does not need to use browser "Back" button.|
|           |If a URL of unpublished poll is entered, user is redirected to polls list page.|
| 3         |Users can login and logout.|
|           |Logged-in users can vote, but allowed only 1 vote per poll. User can change his/her vote on a poll.|
| 4         |Anyone can install app by installation.|
