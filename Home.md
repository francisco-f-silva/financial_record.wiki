# Wiki for the Financial Record API

**Index:**
- [Git workflow](https://github.com/francisco-f-silva/financial_record/wiki/Git-workflow#git-workflow)

**Goal of the project:** Development of an API to register and obtain information related to financial operations made by users. I hope in the future it can become useful to keep track of my spendings, organize them in categories and learn something from my financial behaviour.

**Technologies to be used:** This API will be developed using Java and Spring. It is expected to use a database in SQL, probably PostgreSQL, to store the information related to the users, financial operations, categories of financial operations, etc.

**Examples of API requests meant to be available in the future:**
- Register user
- Register category of financial operation
- Register financial operation of an user
- Get financial operations from a user within a period of time
- Get total spendings of an user within a period of time
- Get spendings of an user within a period of time, organized in categories

## Iterations

**Iteration 0 (planned):**
- Build base structure for API, including dependencies
- Build database

**Iteration 1 (planned):**
- Register user
- Register category of financial operation
- Get all users
- Get all categories of financial operations

**Iteration 2 (planned):**
- Register financial operation
- Get total spendings of user
- Get spendings of user organized by category

## Issues

Issues can have different types:
- TASK
- SUBTASK
- BUG

Issues of type **TASK** should follow the following structure: 

> `TASK X_YYYY {titleOfIssue}`,

> where X is the issue category, YYYY is the number of the issue being the first digit the category.

> Example: `1_1001 Build API base structure` or `2_2001 Register user`

> Existing categories are:
> - 1 - Organization & Base Structure
> - 2 - User Stories 

Issues of type **SUBTASK** should follow the following structure: 

> `SUBTASK X_YYYY_ZZ {titleOfIssue}`,

> where ZZ is the number of the sub-issue inside the main issue's umbrella.

Issues of type **BUG** should follow the following structure: 

> `BUG {titleOfIssue}`.


