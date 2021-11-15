## Contents
- [Product Under Test](#product-under-test)
- [Business Case](#business-case)
    - [Benefits](#benefits)
    - [Risks of Not Testing](#risks-of-not-testing)
- [Test Objectives](#test-objectives)
- [Test Tools](#test-tools)
- [Test Tasks](#test-tasks)
- [Test Schedule](#test-schedule)
- [File Location](#file-location)
- [Responsibilities](#responsibilities)


***

## Product Under Test
Test that the module can create an account, login, and logout, and have up-to-date about list of appointments.

## Business Case
### Benefits
- To make sure user can create an account successfully 
- To make sure user can login successfully
- To make sure user can logout successfully
- To make sure user can view an up-to-date list of appointments

### Risks of Not Testing
- User might not be able to create an account properly
- User can input the wrong information
- User might not be able to login properly
- User can login with wrong information
- User might not be able to logout properly
- User might not be able to view an up-to-date list of appointments

## Test Objectives
- Check if user input the right information to create an account
- Check if user input the right information to login
- User can get the correct access token to login
- User can logout with the current account
- User get the correct and up-to-date list

## Test Tools
- PyTest

## Test Tasks
- Test if the user input all the require information
- Test if the user input the right information
- Test if the user can't input more than the required information
- Test if the user can't input the same citizen id
- Test if the user can login with their username and password successfully
- Test if the user can't login with incorrect username and password
- Test if the user can logout with the current session 
- Test if the user can't logout without a session
- Test if the list is correct and up-to-date

## Test Schedule
| Start Date  | End Date    |
|-------------|-------------|
| 21-Oct-2021 | 23-Oct-2021 |

## File Location
[``` tests/test_login.py``` ](https://github.com/flamxby/government/blob/master/tests/test_login.py)
[``` tests/test_registration.py``` ](https://github.com/flamxby/government/blob/master/tests/test_registration.py)

## Responsibilities
- Product Owner
- Scrum Master

