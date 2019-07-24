# Specification
## Diagram
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/img/wiki/database diagram.png)
## Tables
### Users
| Field | Description |
|---|---|
|_id|create automatic|
|email|user's email|
|fullname|user's fullname|
|password|hash string of user's password|
|about_me|user's short description|

### Questions
| Field | Description |
|---|---|
|_id|create automatic|
|title|question's title|
|content|question's content|
|user_id|who write the question|
|category_id|category which the question belong to|
|best_answer_id|the true answer of the question, is set by asker|