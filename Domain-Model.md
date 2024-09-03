## ku-polls 
## domain model Iteration 1
<img width="764" alt="Screenshot 2567-08-28 at 23 49 52" src="https://github.com/user-attachments/assets/6faf5ff1-3192-4216-a3ba-57dd118e06ee">


## domain model Iteration 3
<img width="840" alt="Screenshot 2567-09-03 at 14 04 14" src="https://github.com/user-attachments/assets/15bbcb86-55b8-438b-8146-eaac22af447b">

```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Vote.objects.filter(choice=self).count()
```



It shows the overall domain model of this project, There are 4 main entities which are:

* Question: This represents a poll question that users can vote on. It has attributes like question_text, pub_date, end_date etc. It has methods to check if the question is published, closed for voting etc. <br>
* Choice: This represents a choice or option that users can vote for in a poll question. It is related to a Question and has attributes like choice_text. It tracks the votes received via the related Vote model. <br>
* Vote: This represents a vote cast by a user for a particular Choice. It captures the user and choice related to the vote.
* User: An individual with an account, eligible to participate in the voting process.

## Relationships
1. Question to Choice: Each Question can present several Choices, forming a one-to-many relationship.
2. Choice's Link to Question: Every Choice is tied to just one Question.
3. Vote: A Vote connects a User to a Choice, indicating their selection.
4. User: Users can cast multiple Votes for different Choices across various Questions