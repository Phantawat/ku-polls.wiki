# KU Polls Project Plan 

Author:  Fatalai Jon    
Revised: 18 Aug 2024

## Statement of Work

The project aims to develop a web application for conducting polls and surveys tailored to the needs of the KU community, as outlined in the [[Requirements]]. The application will be developed in Python and will be compatible with Windows, Linux, and macOS environments.

## Development Process

The development will follow an iterative approach, consisting of four one-week iterations. Each iteration begins on Monday and concludes on Sunday, allowing for regular review and adjustment of the project's progress.

## Project Documents

All project-related documents, including technical specifications, are stored in the project wiki on GitHub. The key documents include:

Project documents include:
- [[Project Plan]]
- [[Requirements]]
- [[Vision and Scope]] statement
- Iteration Plan for each iteration
- Summary of Retrospectives
- Software design documents

Tasks and work items for each iteration are managed via a GitHub Project attached to the repository, which includes a Task Board for tracking progress. Defects and issues are recorded using the GitHub Issue Tracker.

## Workflow

Each iteration follows a structured workflow: 

- Monday: Review and update the Vision, Project Plan, and Requirements. Define the iteration's goal and at least one milestone in the Iteration Plan.
- Midweek: Review and revise the application design as needed for new features. Major work is outlined in the Iteration Plan and documented in the wiki.
- Daily: Define tasks in the Project Backlog on GitHub and track them using the Task Board.
- End of Week: Code is managed using GitHub Flow. A new branch is created from main at the start of the iteration, and work is committed to this branch. After testing, a Pull Request is opened for final review. Upon approval, the branch is merged into main.
- Continuous: Defects and issues are logged in the GitHub Issue Tracker, with tasks automatically linked where applicable.

## Technology and Tools

- The application is written in Python using the Play web framework.
- Bitbucket for source code management, issue tracking, and automated testing.
- Github Wiki for project documents.
- Github Project for backlog, task planning, and iteration task boards.
- Eclipse IDE for coding and running tests.
- Line mobile app for chatting, ordering coffee and food, playing games.


## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn fundamentals of creating a web application using Django. |
|           | App displays a list of recent poll questions. |
|           | Detail page for each poll question displays the question and a list of choices.|
|           | Visitor can choose a poll question and submit a "vote" on it. His/her selection is counted toward the total.|
|           | The poll questions, responses, and vote count are saved in a database.|
|           | A UML class diagram of the domain model is added to project wiki. |
|     2     | Apply page styling using CSS. |
|           | Separate sensitive configuration data from source code.|
|           | Each poll may have an end date that is the final date for submitting a choice. |
|           | Improved Navigation. Can navigate between pages without voting and without using the browser "back" button. |
|           | Unit tests and code coverage are run automatically when new code is pushed to Github. |
|     3     | Add authentication in order to vote. A visitor must authenticate ("log in") to submit a choice. |
|           | An authenticated user can view and change his/her previous "vote". |
|           | Unauthenticated visitors can view polls and results, but cannot vote. |
|     4     | Create data fixtures to initialize users and polls data.|
|           | Ensure application is runnable on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and cleanup all code. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Application displays a list of active poll questions and detail pages with the choices available for each question. |
|           | A visitor can select and submit a choice ("vote") for a poll question. |
|           | Application correctly shows total "votes" for each choice in each poll. The results are persistent across app restarts. |
|           | Domain model established and recorded in wiki as a UML diagram. |
|     2     | Navigation links allow access to any page without using browser "back" button. |
|           | A visitor can view poll results without voting. |
|           | Sensitive configuration parameters and secret can be modified without changing the source code. |
|     3     | Revised domain class model that includes User and Votes owned by a User is recorded on the wiki. |
|           | Username-password authentication works. |
|           | Users are required to authenticate in order to vote. |
|     4     | Application runs on platforms meeting the software requirements. |
|           | Installation includes data to easily create initial user credentials and poll questions. |
