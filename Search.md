# Specification
## Prototype
![](https://github.com/cvn-intern-2019/ant_man_project/blob/develop/public/images/wiki/search.png)
<br/>
## Summary
User use this feature for finding any question.
## Item descriptions
* Item-1 Search input.
* Item-2 Search button.
* Item-3 List of matching question.
## Operations
* When user enter input in item-1:
   - Keyword from item-1 with be sent for searching.
   - The search result will be showed like item-3
* When user click at item-2, user will be redirected to topic view of the best matching result.
* When user click at one of items in result list of item-3, user will be redirected to topic view of the question which user has clicked.
## Schema, data
* Table "Questions"
## Parameters of request
* GET /search

| Change type  | Parameters  | Value  | Note  |
|---|---|---|---|
| Add  | keyword | String  | search input of user  |