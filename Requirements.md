# KU Polls Requirements

## Functional Requirements
### Poll Creation

- The application should allow authorized users to create poll or survey questions with multiple choices.
- Each poll question should allow specifying a start and end date (the polling period). If not specified, the poll remains open indefinitely.

### Poll Visibility

- Poll questions should not be visible before their specified start date.
- Poll questions should be visible to all users after the start date, but only authorized users should be able to vote.

### Voting

- Authenticated users should be able to submit a response to any poll question during the polling period.
- A user should be able to view and modify their response any time during the polling period.
- After the polling period ends, no responses or modifications should be allowed.

### Results Viewing

- The application should allow users to view the results of a poll question at any time after the polling period has started.
- Results should display the total number of votes for each choice in a poll.

### Authentication

- The application should require users to authenticate before submitting a vote.
- Unauthenticated users should be able to view poll questions and results but should not be able to vote.

### Data Persistence

- The application should save all poll questions, responses, and vote counts in a database.
- The application should persist data across restarts, ensuring that poll data is not lost.

### User Management

- The application should allow administrators to manage users, including creating, updating, and deleting user accounts.
- User data should be securely stored and handled to protect user privacy.

### Portability

- The application should be portable across different operating systems (Windows, Linux, macOS).
- Installation and setup should be straightforward and well-documented.

### Navigation

- The application should provide intuitive navigation links that allow users to move between pages without needing to use the browser's back button.

## Non-Functional Requirements

### Technology Stack

- The application should be written in Python.
- The Django web framework should be used to develop the application.

### Platform Compatibility

- The application should be portable, meaning it can be installed and run on Windows, Linux, and macOS operating systems.

### Performance

- The application should be able to handle at least 100 concurrent users without significant performance degradation.
- Poll results should be updated and displayed in real-time or with minimal delay.

### Security

- User authentication should be implemented using secure methods, such as OAuth or username/password with hashing.
- Sensitive user data, such as passwords, should be stored securely using encryption or hashing.

### Scalability

- The application should be designed to scale, allowing for future enhancements and increased user load.
- The application should be able to support an expanding number of polls and users without requiring significant architectural changes.

### Usability

- The application should have a user-friendly interface that is easy to navigate and understand.
- The design should be responsive, ensuring usability across different devices and screen sizes.

### Maintainability

- The application codebase should be well-documented, with clear and consistent coding practices.
- The application should include automated tests to ensure code quality and facilitate future development.

### Reliability

- The application should have high availability, with minimal downtime.
- Poll data should be backed up regularly to prevent data loss.

### Compliance

- The application should comply with relevant data protection regulations, ensuring that user data is handled in a legal and ethical manner.
