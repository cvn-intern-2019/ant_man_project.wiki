# Specification
## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/register2.png)
## Summary
If user doesn't have a account, Using this page to create a account.
## Item descriptions
* Item-1: User's email.
* Item-2: User's password.
* Item-3: User's confirm password.
* Item-4: User's fullname.
* Item-5: Captcha confirm.
* Item-6: Button confirm create account.
* Item-7: Click here to go to sign in page.
## Operations
* When user access this page:
   - If user has not logged in yet, this page will be shown.
   - If user has logged in, user will be redirected to home page.
* When user click on item-6, sign up information will be sent for register.
   - If user provide enough infomation and all infomation is valid, user will be redirected to sign in page.
   - If user doesn't provide enough infomation or there are some information is invalid, a notification message will be show.
## Schema
* Table "antman_users"
## Parameters of request
* POST /signup

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | _token  | String  | Hidden CSRF token  |
| Add  | Email  | String  | User's email  |
| Add  | Password  | String  | User's password  |
| Add  | Confirm  | String  | Confirm password  |
| Add  | Fullname  | String  | User's fullname |
## Input Requirement

| Field  | Requirement|
|---|---|
| Email  | unique and must be an email |
| Password| contain characters with length from 5 to 30 and do not contain spaces |
| Confirmpassword| must equal to Password |
| Fullname| only contain aphabet, number, underscore, space |
## Restriction
None.
## Checklist
| Email  |Password   | Confirm password | Full name | Captcha |Expectation response | Passed  |  
|---|---|---|---|---|---|---|
| Empty  | Empty  | Empty  | Empty   | Not check | Ask user to fill|:heavy_check_mark:|
| Empty  | Valid  | Valid  |Valid   | Checked |Ask user to fill email|:heavy_check_mark:|
| Valid  | Empty  | Invalid  |Valid | Checked |Show notifications `Please enter your password.` and `Your password isn't matched.`|:heavy_check_mark:|
| Valid  | Empty  |Empty  |Valid | Checked |Ask user to fill Password and Confirm Password|:heavy_check_mark:|  
| Valid  | Valid  |Valid  |Empty | Checked |Ask to fill full name|:heavy_check_mark:| 
| Valid  | Valid  |Valid  |Valid | Not check |Ask to check captcha|:heavy_check_mark:| 
| Invalid  | Valid  |Valid  |Valid | Checked |Show notification 'Your email is invalid.'|:heavy_check_mark:| 
| Valid  | Invalid  |Valid  |Valid | Checked |Show notification 'Password can't contain space.'|:heavy_check_mark:| 
| Valid  | Invalid  |Invalid  |Valid | Checked |Show notifications `Password can't contain space.` and 'Your password isn't matched.'|:heavy_check_mark:| 
| Valid  | Valid  |Invalid  |Valid | Checked |Show notification `Your password isn't matched.`|:heavy_check_mark:| 
| Valid  | Valid  |Valid  |Invalid | Checked |Show notification `Alphabet, number, underscore, spaces only.`|:heavy_check_mark:| 
| Valid  | Valid  |Valid  |Valid | Not check |Ask user to check captcha|:heavy_check_mark:| 
| Existed  | Valid  |Valid  |Valid | Checked |Show notification `This email has been taken.`|:heavy_check_mark:| 