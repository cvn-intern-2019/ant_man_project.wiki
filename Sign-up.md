## Mock up
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/img/wiki/login2.png)
User must login by this page to use our feature.
## Item descriptions

## Operations
## Schema
## Parameters of request
## Restriction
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
| Valid | Valid  |Valid  |Valid | Expired |Show notification `Session expired. Please verify again.`|:heavy_check_mark:| 
