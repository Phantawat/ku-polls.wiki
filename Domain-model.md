## Domain Model for Iteration 1

Iteration 1: Basic Poll Structure
The initial domain model for KU Polls focuses on the fundamental structure of a poll, which includes the key entities:

- Question: Represents a poll question.
- Choice: Represents the possible answers for a question.

In this model, each question has multiple choices, and each choice is associated with one question.
![image](https://github.com/user-attachments/assets/5102a80a-6b3c-428f-8f15-b18b34638c6a)

## Domain Model for Iteration 3: User and Votes

In Iteration 3, the model evolves to include user interactions and voting. The updated domain model introduces:

- User: Represents an authenticated user who can participate in polls.
- Vote: Links users to the choices they have selected in a poll.

Each user can vote for a choice in a question, and each vote is tied to both the user and the selected choice. This iteration allows for tracking individual user votes and enforcing voting rules such as one vote per user per poll.
![image](https://github.com/user-attachments/assets/dc5736ff-a628-49c0-86df-6b50b8032255)

To count the number of votes for a given choice, you can use Django's ORM capabilities to filter and count the votes efficiently.
```python
from .models import Choice, Vote

def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```


