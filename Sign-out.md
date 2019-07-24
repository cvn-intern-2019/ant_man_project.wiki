## Mock up

## Item descriptions

## Operations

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