# KU Polls Requirements

## Functional Requirements
1. The application should allow authenticated users to create polls or surveys with multiple-choice questions.
2. Each poll or survey question should have its own start and end date (polling period). If not specified, the poll remains open indefinitely.
3. The application should allow authenticated users to submit a response to any poll question during the polling period.
4. Users should be able to view and modify their submitted responses anytime during the polling period.
5. The application should prevent any responses or modifications to a response after the poll’s end date.
6. Poll questions should not be visible to users before the poll's start date.
7. The application should allow anyone to view the results of a poll at any time after the poll's start date.
8. Voting should be restricted to users with a KU login.
9. The application should provide a simple and intuitive web interface for creating, responding to, and viewing poll results.
10. The application should store poll questions, responses, and vote counts persistently in a database.
11. The application should ensure that results are accurately displayed and updated in real-time as users submit their responses.
12. The application should allow users to view their previous responses and make changes within the permitted time frame.
13. The application should include a navigation system that allows users to move between pages without needing to use the browser's back button.

## Non-functional Requirements
1. The application must be written in Python.
2. The application must use the Django web framework.
3. The application should be portable, allowing it to be installed and run on Windows, Linux, and macOS.
4. The application should ensure high availability and be able to handle a large number of simultaneous users without significant performance degradation.
5. The user interface should be responsive and accessible, providing a consistent experience across different devices and screen sizes.
6. The application should use secure authentication methods to protect user data and restrict access to certain features.
7. The application should separate sensitive configuration data from source code, using environment variables or configuration files.
8. The application should include automated testing, with unit tests and code coverage run automatically when new code is pushed to the repository.
9. The application should be maintainable, with clear and well-documented code that follows best practices.
10. The installation process should be straightforward, with clear instructions and minimal manual intervention required.
11. The application should comply with KU’s data protection and privacy policies, ensuring that all user data is handled securely and in accordance with relevant regulations.
12. The application should have a modular architecture, allowing for easy updates, feature additions, and maintenance.
13. The application should include logging and monitoring capabilities to track system performance and user activities, aiding in debugging and performance tuning.
14. The application should be designed for scalability, allowing it to grow and handle increased load as the number of users or polls increases.