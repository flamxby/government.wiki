# Documents
* [Configuration Management Document](https://docs.google.com/document/d/1phzThdSvpvNTnwHAN7w86U3pIBJsdH0z3XNlNER6v-U/edit?usp=sharing)
* [Configuration Management Presentation](https://docs.google.com/presentation/d/1uFZQL06CF5ELv9JrER_eAYUAoNL5czWWwNLo29wpwUo/edit?usp=sharing)

***

# Configuration Management
## IDENTIFY CONFIGURATION ITEMS

- Configuration Items:
  - Documents<API documentation>
  - Source Codes<Functions>

- Unique Identifiers:
```
Top Level of Configuration Item<Configuration Item>
```
> Examples:
> * Documents<API documentation>
> * Source Codes<Functions>

- Specify when each Configuration Item is placed under Configuration Management:
   - Criteria for determining when to place Documents under configuration management include the following: _When all the necessary information is included_
   - Criteria for determining when to place Source Codes under configuration management include the following: _When the codes are ready to test, Module requirements are met_

- Identify the owner responsible:
  - Documents: _Product Owner, Scrum Master_
  - Source Codes: _Development Team_

## ESTABLISH A CONFIGURATION MANAGEMENT SYSTEM
- Establish a mechanism to manage Multiple levels of control
  - **Draft:** Everyone on the team can make changes.
  - **Work-in-progress:** Only the Development Team can make changes.
  - **Released:** Only CCB(Product Owner and Scrum Master) can make changes, and changes will be notified to everyone involved.

## Documents
- Configuration Management System:
  - Where do you store documents?
    - [Information Hub](https://github.com/flamxby/government-information) (Repository in GitHub)
  - How do you arrange documents?
    - Separate documents by type
    - Organize the filing space
    - Label Documents
    - Dispose of unnecessary documents
    - Upload to Information Hub
  - What will be the change control?
    - Schedule a meeting to discuss the change with the team before changing to ensure that the information is correct.
  - Backup & recovery plan for docs
    - We can recover all documents from Google Docs. The original version of all documents is stored in Google Docs, including the draft.
- Access Control
  - Each action on the document is assigned access to each role.

_[Access permission might be changed as appropriate later.]_

| Document action                | Product Owner | Scrum Master | Development Team |
|--------------------------------|:-------------:|:------------:|:----------------:|
| Create the document            |       ✔       |       ✔      |         ✔        |
| Edit the document              |       ✔       |       ✔      |         ✔        |
| Delete the document            |       ✔       |       ✔      |         X        |
| Make a copy of the document    |       ✔       |       ✔      |         ✔        |
| Add a comment to the document  |       ✔       |       ✔      |         ✔        |
| Add suggestion to the document |       ✔       |       ✔      |         ✔        |
| View revision history          |       ✔       |       ✔      |         ✔        |
| Push to Information Hub        |       ✔       |       ✔      |         ✔        |

## Source Codes
- Configuration Management System:
  - Where do you store source code?
    - [GitHub Repository](https://github.com/flamxby/government)
    - Author’s computer
  - Coding/Naming Convention?
    - Coding convention - Flake8
    - Class name - Camel case
    - Files name - Snake case
    - Function name - Snake case
    - Attributes name - Snake case
  - Source code change control?
    - Anyone involved in coding can modify the code at any time in each of their own branches in GitHub repository and create Pull Requests first, then all reviewers have to approve before merging into the master branch.
  - Codes backup and recovery?
    - We can recover all source codes from each author’s computer. The original version of all source codes is stored in each author’s computer, and the draft codes are located in each branch in the GitHub repository.
- Access Control
  - Each action on the document is assigned access to each role.

_[Access permission might be changed as appropriate later.]_

| Repository action                                                       | Product Owner | Scrum Master | Development Team |
|-------------------------------------------------------------------------|:-------------:|:------------:|:----------------:|
| Push to protected branches                                              |       ✔       |       ✔      |         X        |
| Push to (write) the person or team's assigned repositories              |       ✔       |       ✔      |         ✔        |
| Open issues                                                             |       ✔       |       ✔      |         ✔        |
| Close issues they opened themselves                                     |       ✔       |       ✔      |         ✔        |
| Reopen issues they closed themselves                                    |       ✔       |       ✔      |         ✔        |
| Have an issue assigned to them                                          |       ✔       |       ✔      |         ✔        |
| Edit and delete anyone's comments on commits, pull requests, and issues |       ✔       |       ✔      |         ✔        |
| Close, reopen, and assign all issues and pull requests                  |       ✔       |       ✔      |         ✔        |
| Request pull request reviews                                            |       ✔       |       ✔      |         ✔        |
| Submit reviews on pull requests                                         |       ✔       |       ✔      |         ✔        |
| Merge a pull request                                                    |       ✔       |       ✔      |         ✔        |