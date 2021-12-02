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
Service Taker can cancel the appointment of a patient, edit an appointment’s detail, and can view a specific appointment’s detail. Service Site can view all the appointment’s detail with a priority role, and can request the new appointment’s information. The module can view the report of the number of vaccination takers per site per day.



## Business Case
### Benefits
- To make sure users can cancel their appointment
- To make sure users can edit their appointment
- To make sure users can view a specific appointment
- To make sure service site can view the appointment's detail with priority role
- To make sure service site can request the new appointment’s information
- To make sure the module can view the report of the number of vaccination takers per site per day
 

### Risks of Not Testing
- User might not be able to cancel an appointment properly
- User might not be able to edit an appointment properly
- User can input the wrong information while editing
- User might not be able to view a specific appointment
- Service site might not be able to view the appointment's detail with priority role
- Service site might not be able to view all the new appointment's details
- The module might not be able to view the report of the number of vaccination takers per site per day


## Test Objectives
- Check if the user can cancel their appointment
- Check if the user can't cancel other user's appointment
- Check if the user can edit their appointment
- Check if the user can't edit other user appointment
- Check if the user can view a specific appointment
- Check if the user can't view other user appointment
- Service site can view all the priority appointment
- Service site can view all the new appointment
- Make sure the report is correct 
- User can view the report of the number of vaccination takers per site per day


## Test Tools
- PyTest

## Test Tasks
- Test if the user can cancel their appointment
- Test if the user can't cancel appointment that don't exist
- Test if the user can't cancel other user's appointment
- Test if the user can view their appointment
- Test if the user can't view appointment that don't exist
- Test if the user can't view other user's appointment
- Test if the user can edit their appointment
- Test if the user can't edit appointment that don't exist
- Test if the user can't edit other user's appointment
- Test if the service site can view the appointment's detail with priority role
- Test if the non priority appointment won't show up
- Test if the service site can view all the new appointment's details
- Test if the old appointment won't show up
- Test if the report of the number of vaccination takers per site per day is correct

## Test Schedule
| Start Date  | End Date    |
|-------------|-------------|
| 18-Nov-2021 | 20-Nov-2021 |

## File Location
[``` tests/test_reservation.py``` ](https://github.com/flamxby/government/blob/master/tests/test_reservation.py)

## Responsibilities
- Product Owner
- Scrum Master
- Development Team

