# ku-polls domain model
## Iteration 3 Domain Model
From the picture, It shows the domain model which consists of 4 entities:

![image.png](https://cdn.discordapp.com/attachments/1114203359793131562/1280422160019488788/image.png?ex=66d80590&is=66d6b410&hm=f28095d3608fb60e5e1ea317766e66f3583ac06ea41df1f4a5e506134cdc0a61&)

- Question: Represents a poll question that users can vote on. It has attributes like question_text, pub_date, end_date etc. It has methods to check if the question is published, closed for voting etc.
- Choice: Represents a choice or option that users can vote for in a poll question. It is related to a Question and has attributes like choice_text. It tracks the votes received via the related Vote model.
- Vote: Represents a vote cast by a user for a particular Choice. It captures the user and choice related to the vote.
- User: Represents the user accounts who can participate in polls. It leverages the built-in Django User model.

## Relationships between entities:
- A Question can have multiple Choices associated with it.
- A Choice can have many parent question.
- A Vote is related to one Choice and one User, capturing who voted for what.
- A User can have multiple Votes across different Choices and Questions