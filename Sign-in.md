# Specification
## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/login2.png)
<br/>
## Summary
User must login by this page to use our feature.
## Item descriptions
* Item-1 Email which user use to register.
* Item-2 Password which user set at the register form.
* Item-3 Click here to submit your login.
* Item-4 if user hasn't a account, click here go to sign up page.
## Operations
* When user access this page:
   - If user has not logged in yet, this page will be shown.
   - If user has logged in, user will be redirected to home page.
* When user click on item-4, login information will be sent for authentication.
   - If email and password matched, user will be redirected to homepage.
   - If email and password mismatched, user will be ask to re-check and enter correct login information.
   - If user doesn't provide enough infomation, a notification message will be show.
## Schema, data
* Table "antman_users"
## Parameters of request
* POST /signin

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | _token  | String  | Hidden CSRF token  |
| Add  | Email  | String  | User's email  |
| Add  | Password  | String  | User's password  |
## Restriction
None.
## Checklist
| Email  |Password   |  Expectation response | Passed  |  
|---|---|---|---|
| Empty  | Empty  | Ask user to fill  | :heavy_check_mark:  |  
|  Empty | Any  | Ask user to fill email  |  :heavy_check_mark: |   
|  Any | Empty  | Ask user to fill password  |  :heavy_check_mark: |   
|  Invalid | Any  | Show notification `Your email is invalid!`  |  :heavy_check_mark: |   
|  Incorrect | Any  | Show notification `The email or password is incorrect.`  |  :heavy_check_mark: |   
|  Any | Incorrect  | Show notification `The email or password is incorrect.`  |  :heavy_check_mark: | 
| Correct  | Match  | Redirect to Homepage  |  :heavy_check_mark: |     
| Correct  | Mismatch  | Show notification `The email or password is incorrect.`  |  :heavy_check_mark: |  