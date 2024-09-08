# ku-polls domain model
## Iteration 1 Domain Model
From the picture, It shows the domain model which consists of 4 entities:

![image.png](https://cdn.discordapp.com/attachments/1272742975419453490/1282364198650908796/image.png?ex=66df163a&is=66ddc4ba&hm=0f7bd689d38d4e9ed705e89ca7ac1868b980dc643cf53c23030b410d467290f0&)

## Iteration 2 Domain Model
From the picture, It shows the domain model which consists of 4 entities:

![image.png](https://media.discordapp.net/attachments/1272742975419453490/1282364660351238278/image.png?ex=66df16a8&is=66ddc528&hm=483b8716f8c0fc86ba42c92be2b390fa2eef5b0e683b7c3e8ecd04a7942d5073&=&format=webp&quality=lossless&width=1320&height=367)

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