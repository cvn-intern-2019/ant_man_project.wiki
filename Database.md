# Specification
## Diagram
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/img/wiki/database%20diagram.png)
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
|Total_like|summary of like count|
|Total_dislike|summary of dislike count|
|Total_answer|summary of answer count|


### Answers
| Field | Description |
|---|---|
|_id|create automatic|
|content|answer's content|
|user_id|who write the answer|
|question_id|the question which the answer reply|
|Total_like|summary of like count|
|Total_dislike|summary of dislike count|


### Categories
| Field | Description |
|---|---|
|_id|create automatic|
|name|category's name|

### Attachmanets
| Field | Description |
|---|---|
|_id|create automatic|
|name|file name|
|type|file type|
|path|file path|
|postable_id|id of answer or question which this attachment belong to|
|postable_type|decide which this attachment belong to "question" or "answer"|

### Notifications
| Field | Description |
|---|---|
|_id|create automatic|
|content|notification's content|
|user_id|who will be notified|
|postable_id|id of answer or question which this attachment belong to|
|postable_type|decide which this attachment belong to "question" or "answer"|

### User_Question_Answer
| Field | Description |
|---|---|
|action|"like" or "dislike"|
|user_id|who do the action|
|postable_id|id of answer or question which this attachment belong to|
|postable_type|decide which this attachment belong to "question" or "answer"|