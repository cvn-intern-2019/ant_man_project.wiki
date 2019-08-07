## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/specific_topica.png)

## Item descriptions
* Item-1: Avatar and name of user who created the topic.
* Item-2: Title of the topic.
* Item-3: Category of the topic.
* Item-4: Content of the topic.
* Item-5: Time when the topic created.
* Item-6: Total likes of the topic.
* Item-7: Total dislikes of the topic.
* Item-8: Total answers of the topic.
* Item-9: If the signed-in user is the one who created the topic, edit button will be showed.
* Item-10: If the signed-in user is the one who created the topic, delete button will be showed.
* Item-11: Markdown editor.
* Item-12: Add attachments (zip, rar only). 
* Item-13: Submit button.
* Item-14: Avatar and name of user who answered the topic.
* Item-15: Content of the answer.
* Item-16: Total likes of the answer.
* Item-17: Total dislikes of the answer.
* Item-18: If the signed-in user is the one who answered the topic, edit button will be showed.
* Item-19: If the signed-in user is the one who created the topic, best answer button will be showed.
* Item-10: Time when the answer created.
## Operations
* When user access this page:
   - If user has not logged in yet, the page will look like the below picture.
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/specific_topic2a.png)
   - If user is neither the one who created the topic nor the one who answered, the page will look like the below picture.
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/specific_topic1a.png)
   - If user is the one who created the topic, the page will look like the below picture.
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/specific_topic3a.png)
* When user click on the Item-6, user will like the topic. Total likes of the topic will be increased by 1.
* When user click on the Item-7, user will dislike the topic. Total dislikes of the topic will be increased by 1.
* When user click on the Item-9, user will be navigated to the edit question page.
* When user click on the Item-10, an alert will be showed up asking user's confirmation. If user click yes, the whole topic including questions and answers will be deleted.
* User can insert answer through Item-11 with markdown syntax. Click on the link below to learn more about markdown syntax:
[https://www.markdownguide.org/basic-syntax/](https://www.markdownguide.org/basic-syntax/)
* When user click on the Item-12, user can add attachments to the answer. A file browser will be showed up so that you can choose the file you want to add.
* When user click on the Item-13, user can submit the answer. The answer will be posted.
* When user click on the Item-16, user will like the answer. Total likes of the answer will be increased by 1.
* When user click on the Item-17, user will dislike the answer. Total dislikes of the answer will be increased by 1.
* When user click on the Item-18, user will be navigated to the edit answer page which is quite similar to view topic page.
* When user click on the Item-19, user will choose that answer is the best answer to the question.
## Schema, data
* Table "antman_questions", "antman_users", "antman_notifications", "antman_categories", "antman_user_question_answer"
## Parameters of request
* GET /
* POST /
## Restriction
None.
## Checklist
Updating