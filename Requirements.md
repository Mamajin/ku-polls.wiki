# KU Polls Requirements

## Functional Requirements
1. Poll or survey questions have multiple choices where the respondent chooses one. 
2. Each poll question can have its own specific start and end date (the polling period). If not specified, then a poll remains open indefinitely.
3. Authenticated users can submit a response to any poll question during the polling period.
4. A user can revisit a poll page to view his/her response and can change it during the polling period.
5. No responses or change to a response are allowed after a poll's end date.
6. Poll questions are not visible before a poll's starting date.
7. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll. 
8. Voting may be restricted to people with a KU login.
9. The application will be portable with a simple installation procedure.

## Nonfunctional Requirements
1. This program is written in Python
2. This program's main framework is Django
3. Portable. This program can be used on any device