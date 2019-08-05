# Specification
## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/manage_question.png)
## Summary
User use this feature for edit or remove the questions of this user.
## Item descriptions
* Item-1 Title of question.
* Item-2 created time of question.
* Item-3 category of question.
* Item-4 edit question.
* Item-5 remove question.
## Operations
* When user access this page:
   - If user has not logged in yet, user will be redirected to sign in page.
   - If user has logged in, this page will be shown.
* When user click on item-1, user will be redirected to view topic of the clicked topic.
* When user click on item-4, user will be redirected to view Edit topic of this topic.
* When user click on item-5, the confirm message will be shown and this topic will be removed if user confirm "Yes".
## Schema, data
* Table "antman_questions", "antman_answers"
## Parameters of request
* GET /question/edit or /question/remove

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | id | String  | Question's id  |