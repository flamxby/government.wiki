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
Service Taker can create an appointment for a patient.

## Business Case
### Benefits
- To make sure users can create an appointment successfully 

### Risks of Not Testing
- User might not be able to create an appointment properly
- User can input the wrong format of date
- User can input the same date
- User can input the date in the past

## Test Objectives
- Check if the user input the right information to create an appointment
- Check if the user input the right format of date
- User can create an appointment successfully
- User can't create an appointment on the same date
- User can't create an appointment on the date that is in the past

## Test Tools
- PyTest

## Test Tasks
- Test if the user input all the required information
- Test if the user input the right format of date
- Test if the user can't input the date in the past
- Test if the user can't input the same date

## Test Schedule
| Start Date  | End Date    |
|-------------|-------------|
| 02-Nov-2021 | 04-Nov-2021 |

## File Location
[``` tests/test_reservation.py``` ](https://github.com/flamxby/government/blob/master/tests/test_reservation.py)

## Responsibilities
- Development Team

