# KU Polls Vision and Scope
Author: Sittanat <br>
Revised: 20 Aug 2024

# Background
KU staff and students often want to conduct polls or surveys within KU or a community inside of KU. These polls or surveys provide input for making decisions, planning events, and learning others' preferences and ideas.

The most common poll/survey questions are multiple choice, where the poll taker selects from a list of choices. Some poll questions accept a free-form textual response.

There are applications for this on the Internet, such as Google Forms and SurveyMonkey, but they all have limitations or unwanted features.
Google Forms is clumsy and has no automatic way to set a start and end date.

SurveyMonkey has limits on free forms, including limits on the number of survey items and number of responses. And no way to limit respondents to people at KU.
# Stakeholders and Their Interests
| Stakeholder  | Goal or Needs |
| ------------- | ------------- |
| Event Organizer |Easy way to get custom user feedback on an event.|
| Student Groups | Query members preferences or opinions, see ongoing results.|
|Poll Respondent |Find and respond to a poll quickly, have my identity protected, see a summary of how others have responded.|
|Event Participant|See how everyone responds to a poll about the event.|
# Vision
For the KU community who want to conduct surveys and polls open to the community, and who may wish to specify a date range for the survey or poll; our product is an easy to use web application that provides ability to submit a choice on poll items, and view or modify one’s choice any time during the polling period. It also allows everyone to see the results of a poll or survey.
# Additional Detail
The opening and closing dates for each poll/survey question are optional. A question is not visible to web visiters before the opening date,
and voting or modifying an existing vote is not allowed after the closing date, but the poll/survey and results can be viewed after the closing date.
# Alternative Products and Solutions
There are other free web-based applications for conducting polls and surveys. Two such products are:

* Google Forms - can have several types of questions including multiple choice, matrix, short answer, and free-form long answer. The form owner can manually enable/disable collecting responses and limit the scope to a Google organization.

* Survey Monkey - claims to be the world's most popular application for online surveys. It offers a wide variety of forms and templates, including event registration, feedback forms, and evaluation forms.

These both have limitations or unwanted features.

* Google Forms is clumsy and a returning visitor cannot see his previously submitted choices, but he can submit new choices if the form settings are set to allow it. Google Forms do not have a setting for automatic start and end dates; the form creator must manually enable/disable responses.

* SurveyMonkey has limits on free forms, including a limit of 10 questions and limit on number of responses.
# Main Features
1. Poll or survey questions have multiple choices where the respondent chooses one. Each poll question can have its own specific start and end date (the polling period). If not specified then a poll remains open indefinitely.
2. Authenticated users can submit a response to any poll question during the polling period.
3. A user can revisit a poll page to view his/her response and can change it during the polling period.
4. No responses or changes to a response are allowed after a poll's end date.
5. Poll questions are not visible before a poll's starting date.
6. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll.
7. Voting may be restricted to people with a KU login.
The application will be portable with a simple installation procedure.
# Optional Features For Staged Release
These features will not be in the initial release but may be added to future releases.

* Expanded Poll Creation: Authorized users can create polls with multiple formats and optional polling periods.
* Additional Poll Formats: Future versions may include formats like linear scales, multiple responses, or short answers.
* OAuth Integration: Implementing OAuth as an alternative authentication method.

# Features Not To Be Implemented
1. IP-based or Username-specific Response Limiting: Responses will not be limited by IP address or specific usernames/email addresses.
2. Custom User Interface for User Management: The system will rely on existing frameworks for adding users through an admin interface or data import functions.

# References
[Advantis](https://www.edvantis.com/blog/project-vision-in-software-development/) has good suggestions on creating a vision.
