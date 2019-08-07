## Prototype
### Add
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/Addtopic.png)
### Edit
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/Edittopic.png)

## Item descriptions
* Item-1: Text box which user can type the subject of topic.
* Item-2: Dropdown list contains all categories of topic that is got from database.
* Item-3: Users can attach files by clicking this button or drag and drop file to this area
* Item-4: Text area which user type the content of topic
* Item-5: After entering the required information, the user presses this button to create a new topic or save changes for editing topic.

## Operations
### Add
* When user click on item-5:
   - If user provide enough information and all information is valid, a new topic will be created and website will redirect to View topic page.
   - If user doesn't provide enough information or there are some information is invalid, a notification message will be show.
### Edit
* The information of that topic will be filled in the corresponding fields, users can edit directly on it. Then click Item-5 to save the changes

## Schema, data
* Table "antman_questions", "antman_users", "antman_categories".
## Parameters of request
* POST/addtopic

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | _token  | String  | Hidden CSRF token  |
| Add  | Title  | String  | Topic's title  |
| Add  | Category_id  | String  | Category's id  |
| Add  | Content  | String  | Topic's content  |
| Add  | Attachment_path | String | attachment file's path|

* POST/edittopic

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Edit  | _token  | String  | Hidden CSRF token  |
| Edit  | Title  | String  | Topic's title  |
| Edit  | Category_id  | String  | Category's id  |
| Edit  | Content  | String  | Topic's content  |
| Add  | Attachment_path | String | attachment file's path|


## Restriction
None.
## Input Requirement
| Field  | Requirement|
|---|---|
| Topic title  | required to enter and limit not to exceed 100 characters |
| Category| required to choose |
| Content| required to enter, using markdown standard |
| Attachment| Zip, rar only |
