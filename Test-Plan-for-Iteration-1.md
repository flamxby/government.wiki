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
Service Site can get an up-to-date list of appointments. The user can create an account, log in, and log out, and the module has an up-to-date list of appointments.

## Business Case
### Benefits
- To make sure users can create an account successfully 
- To make sure users can log in successfully
- To make sure users can log out successfully
- To make sure users can view an up-to-date list of appointments

### Risks of Not Testing
- User might not be able to create an account properly
- User can input the wrong information
- User might not be able to log in properly
- User can log in with wrong information
- User might not be able to log out properly
- User might not be able to view an up-to-date list of appointments

## Test Objectives
- Check if the user input the right information to create an account
- Check if the user input the right information to log in
- User can get the correct access token to log in
- User can log out with the current account
- User get the correct and up-to-date list

## Test Tools
- PyTest

## Test Tasks
- Test if the user input all the required information
- Test if the user input the right information
- Test if the user can't input more than the required information
- Test if the user can't input the same citizen id
- Test if the user can log in with their username and password successfully
- Test if the user can't log in with an incorrect username and password
- Test if the user can log out with the current session 
- Test if the user can't log out without a session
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

