## Personal information
### Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/master/public/images/wiki/editprofile_information.png)
### Item descriptions
* item-1: Avatar display of user
* item-2: Change avatar of user
* item-3: Personal information button
* item-4: Function change password of user button
* item-5: Function manage questions button
* item-6: Function manage answers button
* item-7: Function logout button <br/>
When you click on the personal information button, the screen will display:
* item-8: Email address box, only viewed but not corrected.
* item-9: Fullname box
* item-10: About me box
* item-11: Button save
* item-12: Button reset
### Operations
![](https://github.com/cvn-intern-2019/ant_man_project/blob/master/public/images/wiki/editprofile_information2.png)
* item-8: The email of the user will be displayed. User will not be able to change email.
* item-9: Users who want to change fullnames will enter here.
* item-10: User can describe something about me by entering here.
* item-11: When you click on the save button, all changes will be saved.
* item-12: When you click on the reset button, the input form will return to the previous state.
### Schema, data
Table "antman_users"
## Input Requirement

| Field  | Requirement|
|---|---|
| Fullname| Below 50 characters include spaces |
| About me| Below 500 characters include spaces |
## Change password
![](https://github.com/cvn-intern-2019/ant_man_project/blob/master/public/images/wiki/editprofile_changepassword.png)
## Input Requirement

| Field  | Requirement|
|---|---|
| Curent password| Same as the current password |
| New password| Over 5 characters and less than 30 characters, there are special characters and no spaces |
| Confirm password|Confirm the new password |
### Item descriptions
* item-1: Function change password button.
* item-2: Current password box.
* item-3: New password box
* item-4: Confirm password box
* item-5: Button save
* item-6: Button reset
### Operations
* When the user wants to change the password, the user will enter the old password into the current password box in item-2.
* The user will then enter the new password in the new password box in item-3 and confirm the password again in the confirm password box in item-4.
* After entering all the information, the user will click on the save button to save in item-5 or click on the reset button in item-6, the input form will return to the previous state.