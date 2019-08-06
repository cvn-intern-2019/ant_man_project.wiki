# Specification
## Diagram
![](https://github.com/cvn-intern-2019/ant_man_project/blob/master/public/images/wiki/database%20diagram.png)
## Tables
### antman_users
| Field | Description |
|---|---|
|_id|create automatic|
|email|user's email|
|fullname|user's fullname|
|password|hash string of user's password|
|about_me|user's short description|

### antman_questions
| Field | Description |
|---|---|
|_id|create automatic|
|title|question's title|
|content|question's content|
|user_id|who write the question|
|category_id|category which the question belong to|
|best_answer_id|the true answer of the question, is set by asker|
|attachment_path|link of attachment file|
|Total_like|summary of like count|
|Total_dislike|summary of dislike count|
|Total_answer|summary of answer count|


### antman_answers
| Field | Description |
|---|---|
|_id|create automatic|
|content|answer's content|
|user_id|who write the answer|
|question_id|the question which the answer reply|
|attachment_path|link of attachment file|
|Total_like|summary of like count|
|Total_dislike|summary of dislike count|


### antman_categories
| Field | Description |
|---|---|
|_id|create automatic|
|name|category's name|

### antman_notifications
| Field | Description |
|---|---|
|_id|create automatic|
|user_id|who will be notified|
|actor_id|who make the action|
|action|which create a notification|
|target|which the notification talk about (answer or question)|
|question_id|id of question which having a notification|
|is_read|show the status of notification|

### antman_user_question_answer
| Field | Description |
|---|---|
|action|"like" or "dislike"|
|user_id|who do the action|
|postable_id|id of answer or question which this attachment belong to|
|postable_type|decide which this attachment belong to "question" or "answer"|