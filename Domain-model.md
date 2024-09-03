Domain Model for Iteration 1
![Iteration 1 Domain model](https://cdn.discordapp.com/attachments/541621725343907850/1280422121788674060/UMLDomainDiagram.png?ex=66d80586&is=66d6b406&hm=551bb3f27fd7adb40851bee87036f0f16542bd94ddc29556dc99a9e3c989c9c8&)

Domain Model for Iteration 3: User and Votes
![Iteration 3 Domain model](https://cdn.discordapp.com/attachments/541621725343907850/1280423616747540520/image.png?ex=66d806eb&is=66d6b56b&hm=1168a285a2554cb8751aa69134ae4413599d09139229e8340daf54a2cc18bf9c&)

In Iteration 3 I added users (django.contrib.auth.models.User objects) and Votes.
A `Vote` is a vote by a User for a Choice.
Hence a `model` for Vote might be

```python
from .models import Choice, Vote

def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```


