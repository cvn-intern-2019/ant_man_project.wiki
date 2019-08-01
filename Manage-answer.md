# Specification
## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/manage%20answer.png)
## Summary
User use this feature for edit the answers of this user.
## Item descriptions
* Item-1 Title of question.
* Item-2 cotent of answer.
* Item-3 created time of answer.
* Item-4 category of question.
* Item-5 edit answer.
## Operations
* When user access this page:
   - If user has not logged in yet, user will be redirected to sign in page.
   - If user has logged in, this page will be shown.
* When user click on item-1, user will be redirected to view topic of the clicked topic.
* When user click on item-5, user will be redirected to view edit of this answer.
## Schema, data
* Table "Answers"
## Parameters of request
* GET /answer/edit

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | id | String  | Answer's id  |