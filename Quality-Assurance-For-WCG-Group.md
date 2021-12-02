# Documents
* [Quality Assurance Document](https://docs.google.com/document/d/1mmDAqLHqR8ECUIZMqY4f5pdNdEvqc90ainyMmfTvqDM/edit?usp=sharing)
* [Quality Assurance Presentation](https://docs.google.com/presentation/d/1vxgoyYxfS773_D230VgdBo-CW5R0_5MIb47v_F0vxpA/edit?usp=sharing)

***

# Quality Assurance
## QA1.1 Evaluate Processes
| Process                   | Process Evident             | Audit Result                                                                                                                               | Evident                            | Progress |
|---------------------------|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|----------|
| Project Planning          | Project Schedule            | All tasks are on time                                                                                                                      | Gantt Chart                        | 100%     |
| Configuration Management  | Document System             | The Documents are nicely arranged and complete.                                                                                            | Github repository Wiki             | 100%     |
|                           | Document Access Control     | “APIs Data format” document and “Database Design Figma” document in the Github wiki can be edited by anyone.                               | Github repository Wiki             | 80%      |
|                           | Source Code System          | Source codes are stored in the Github repository. The naming conventions are correct. Have multiple branches.                              | Github repository                  | 100%     |
|                           | Source Code Access Control  | Have to pull requests that need approval before merging into the master branch but there is no approval from the team member before merging. | Pull requests in Github repository | 50%      |
| Process Monitor & Control | Commitment Review           |  All project documents and code are complete and are in the Github repository.  Pull requests are not properly described.  Members commented instead of approving before the merge.                                                            | Github repository                  | 60%      |
|                           | Issues & Corrective Actions | 9 Unresolved issues from other people not from the WCG team that opened for a week.                                                        | Issues in Github repository        | 0%       |

## QA1.2 Evaluate Products
| User Story | Description                                    | Progress                                                                             | In Unit              | Audit Result                                                                  |
|------------|------------------------------------------------|--------------------------------------------------------------------------------------|----------------------|-------------------------------------------------------------------------------|
| US1        | Save information from Server taker to database | 100%                                                                                 | Database Record      | OK                                                                            |
| US2        | Accept reservation data from service taker     | 100%                                                                                 | Reservation Accept   | OK                                                                            |
| US3        | Accept cancellation from service taker         | 0%                                                                                   | Cancel Reservation   | Incomplete: Can’t cancel the reservation by ID (Error says “invalid citizen ID”). |
| US4        | Accept report from service taker               | 100%                                                                                 | Vaccinated Function  | OK                                                                            |
| US5        | Validate vaccine booking information           | 100%                                                                                 | Reservation Validate | OK                                                                            |
| US6        | Vaccine Classification                         | 100%                                                                                 | Input Vaccine Type   | OK                                                                            |
| US7        | Webpage for listing API                        | 100%                                                                                 | Webpage for API      | OK                                                                            |
| US8        | Logging                                        | We can’t grade the percentage of progress and audit results because we can’t verify. |                      |                                                                               |


## Corrective Action Required
### QA1.1 Evaluate Processes
#### Configuration Management

**Document Access Control:** Restrict editing permission from other people that are not from the WCG team in “[APIs Data format](https://codeshare.io/dwA9YR)” document and “[Database Design Figma](https://www.figma.com/file/Uo93T0dabbvsBekNB4yDIj/WorldClassDatabase?node-id=0%3A1)” document.
         
**Source Code Access Control:** Use the approve function when reviewing the code in Github pull requests instead of commenting.                 
#### Process Monitor & Control
**Commitment Review:** Describe the changes you added for the pull request.
Approve the changes instead of commenting on the pull request.

**Issues & Corrective Actions:** Acknowledge the [issues](https://github.com/WorldClassProgrammers/Government-APIs/issues) by commenting on it or fixing the issues as soon as possible.                    

### QA1.2 Evaluate Products
**US3:** Can’t cancel a reservation by ID. Test by creating a reservation then try to delete it. The response code is 200 but the response body is 
```
{
  "feedback": "cancel reservation failed: invalid citizen ID"
}
```
and the database doesn’t delete the reservation.
Make sure the response code represents the feedback in the response body and make the function work.

**US8:** Team members can’t find the logging to test. We think it is better if we can test it because it is in the US. 

**Additional Suggestions:** “`is_risk`” parameter in registration endpoints does not work properly. (Team members inputted True but the response body and the database shows False)

