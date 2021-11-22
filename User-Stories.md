# Documents
* [User Stories Document](https://docs.google.com/document/d/1Dophc_4eZlWJ9U2j5ZpkZgf_QABirCX_Oah5ddnyMVI/edit?usp=sharing)
* [User Stories Presentation](https://docs.google.com/presentation/d/1CDGxYnXnD_BmAbxId7MS8cho0NelSyvZdL5h8_xtklY/edit?usp=sharing)

***
# User Stories
<html>
    <head>
        <!-- <style>
            th {
                text-align: left;
            }
        </style> -->
    </head>
    <body>
        <!-- Start: US_1 -->
        <b>User Story ID: US_1</b>
        <table>
            <thead>
                <tr>
                    <th ><b>Title:</b> Service Site can get an up-to-date list of appointments</th>
                    <th ><b>Priority:</b> Must Have</th>
                    <th ><b>Estimate:</b> 1 day</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Site
                        <br>
                        <b>I want</b> have up-to-date about list of appointments
                        <br>
                        <b>so that</b> the service taker can look at the full appointments’ list
                    </td>
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a service site
                        <br>
                        <b>When</b> I sent the GET request to get the list
                        <br>
                        <b>Then</b> the service taker will received the full appointments’ list
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_1 -->
        <br>
        <!-- Start: US_2 -->
        <b>User Story ID: US_2</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Service Taker can create an appointment for a patient</th>
                    <th ><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 8 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Taker
                        <br>
                        <b>I want</b> to create an appointment for a patient: site ID, Date, User ID, Time
                        <br>
                        <b>so that</b> the appointment information will be in the database for later access
                    </td>
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a user who wanted an appointment
                        <br>
                        <b>When</b> the user sent the POST request with the appointment information
                        <br>
                        <b>Then</b> the information will be saved in the database
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_2 -->
        <br>
        <!-- Start: US_3 -->
        <b>User Story ID: US_3</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Service Taker can cancel the appointment of a patient</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 2 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Taker
                        <br>
                        <b>I want</b> to cancel the appointment information on a specific site: site ID, Date, User ID, Time
                        <br>
                        <b>so that</b> the appointment information will be cancel and deleted from the database
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a user who wanted to cancel an appointment
                        <br>
                        <b>When</b> the user sent the POST/DELETE request to cancel a specific appointment at a specific site
                        <br>
                        <b>Then</b> the appointment information will be deleted from the database
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_3 -->
        <br>
        <!-- Start: US_4 -->
        <b>User Story ID: US_4</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Service Taker can edit an appointment’s detail</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 5 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Taker
                        <br>
                        <b>I want</b> to edit an appointment’s detail: site ID, Date, User ID, Time
                        <br>
                        <b>so that</b> the appointment information can be edit and save in the database
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a user who wanted to edit an appointment
                        <br>
                        <b>When</b> the user sent the POST request with the appointment information
                        <br>
                        <b>Then</b> the new information will be updated and saved in the database
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_4 -->
        <br>
        <!-- Start: US_5 -->
        <b>User Story ID: US_5</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Service Taker can view a specific appointment’s detail</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 1 day</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Taker
                        <br>
                        <b>I want</b> to view a specific appointment detail: site ID, Date, User ID, Time
                        <br>
                        <b>so that</b> the service taker can look at the details of a specific site
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a user who wanted to view a specific appointment detail
                        <br>
                        <b>When</b> the user sent the GET request to get a specific appointment detail
                        <br>
                        <b>Then</b> the service taker will received the specific appointment detail
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_5 -->
        <br>
        <!-- Start: US_6 -->
        <strike><b>User Story ID: US_6</b>
        <table>
            <thead>
                <tr>
                    <th width="60%""><b>Title:</b> Service Site can view all the appointment’s detail with a priority role</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 3 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Site
                        <br>
                        <b>I want</b> the appointment detail with priority role of each appointment
                        <br>
                        <b>so that</b> I can arrange the queue for people in-need first
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> an authorized person who wants the detail of the priority role
                        <br>
                        <b>When</b> the authorized person sent the GET request to get a specific appointment detail with priority role
                        <br>
                        <b>Then</b> the authorized person will received the specific appointment detail with priority role and can adjust the queue accordingly
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_6 -->
        </strike>
        <br>
        <!-- Start: US_7 -->
        <b>User Story ID: US_7</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Service Site can request the new appointment’s information</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 8 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Service Site
                        <br>
                        <b>I want</b> the new appointment’s information
                        <br>
                        <b>so that</b> the service site can adjust the queue according to the new information
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> an authorized person wanted to get any new appointment’s information
                        <br>
                        <b>When</b> an authorized person sent the GET request to get the new information
                        <br>
                        <b>Then</b> an authorized person will received all the new appointments’ information
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_7 -->
        <br>
        <!-- Start: US_8 -->
        <b>User Story ID: US_8</b>
        <table>
            <thead>
                <tr>
                    <th width="40%"><b>Title:</b> Government can view the report of <br>the number of vaccination takers per site per day</th>
                    <th><b>Priority:</b> Could Have</th>
                    <th><b>Estimate:</b> 13 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> Government
                        <br>
                        <b>I want</b> to view the report of the number of vaccination takers per site per day
                        <br>
                        <b>so that</b> the report will show the information of the number of vaccination takers per site per day
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> a government who wants to see information about the number of vaccination takers per site per day
                        <br>
                        <b>When</b> a government sent the GET request to get the information of the number of <br>vaccination takers per site per day detail
                        <br>
                        <b>Then</b> a government will received the information of the number of vaccination takers per site per day detail
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_8 -->
        <br>
        <!-- Start: US_9 -->
        <b>User Story ID: US_9</b>
        <table>
            <thead>
                <tr>
                    <th width="60%"><b>Title:</b> Authentication</th>
                    <th><b>Priority:</b> Must Have</th>
                    <th><b>Estimate:</b> 8 days</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td colspan="3">
                        <b>User Story:</b>
                        <br>
                        <b>As a</b> User
                        <br>
                        <b>I want</b> to create an account, login, and logout
                        <br>
                        <b>so that</b> the user can access API
                </tr>
                <tr>
                    <td colspan="3">
                        <b>Acceptance Criteria:</b>
                        <br>
                        <b>Given</b> the user input a username and password
                        <br>
                        <b>When</b> the user sent the username and password into the system
                        <br>
                        <b>Then</b> the user can access the methods in the API
                        <br>
                    </td>
                </tr>
            </tbody>
        </table>
        <!-- End: US_9 -->
    </body>
</html>