## 1. Alcance
It defines parameters like
Who will review the document?
Who will approve this document?
Software Testing activities carried out with timelines
Testing de aplicación móvil Vinilos.
 
Scope and Overview is the first section of the test strategy paper. Any product’s overview includes information about who should approve, review, and use the document. The testing activities and phases that must be approved were also described in the test strategy paper.
An overview of the project, as well as information on who should utilize this page. 
Include information such as who will evaluate and approve the document. 
Define the testing activities and phases that will be performed, as well as the timetables that will be followed in relation to the overall project timelines stated in the test plan.
 
## 2. Metodología
It defines
- Process of testing
- Testing levels
- Roles and responsibilities of each team member
Types of Testing ( Load testing, Security testing, Performace testing etc.)
Testing approach & automation tool if applicable
Adding new defects, re-testing, Defect triage, Regression Testing and test sign off
 
Testing methodology is the next module in the test strategy document, and it is used to specify the degrees of testing, testing procedures, roles, and duties of all team members. The change management process, which includes the modification request submission, pattern to be utilized, and activity to manage the request, is also included in the testing strategy. Above all, if the test plan document is not properly established, it may result in future errors or blunders. This module is used to specify the following information-
Define the testing process, testing level, roles, and duties of each team member.
Describe why each test type is defined in the test plan (for example, unit, integration, system, regression, installation/uninstallation, usability, load, performance, and security testing) should be performed, as well as details such as when to begin, test owner, responsibilities, testing approach, and details of automation strategy and tool (if applicable).
 
 
## 3. Ambientes
Define the number of requirement and setup required for each environment
Define backup of test data and restore strategy
 
Testing Environment Specification is another section of the test strategy paper. The specification of the test data requirements, as we well know, is quite important. As a result, the testing environment specification in the test strategy document includes clear instructions on how to produce test data. This module contains information on the number of environments and the required setup. The strategies for backup and restoration are equally important.
The information about the number of environments and the needed configuration for each environment should be included in the test environment setup. 
For example, the functional test team might have one test environment and the UAT team might have another. 
Define the number of users supported in each environment, as well as each user’s access roles and software and hardware requirements, such as the operating system, RAM, free disc space, and the number of systems. 
It’s just as crucial to define the test data needs. 
Give specific instructions on how to generate test data (either generate data or use production data by masking fields for privacy). 
Define a backup and restoration strategy for test data. 
Due to unhandled circumstances in the code, the test environment database may encounter issues. 
The backup and restoration method should state who will take backups when backups should be taken, what should be included in backups, when the database should be restored, who will restore it, and what data masking procedures should be implemented if the database is restored.
 
 
## 4. Herramientas
Espresso.
Automation and Test management tools needed for test execution
Figure out a number of open-source as well as commercial tools required, and determine how many users are supported on it and plan accordingly
 
Testing tools are an important part of the test strategy document since it contains all of the information on the test management and automation tools that are required for test execution. The necessary approaches and tools for security, performance, and load testing are dictated by the details of the open-source or commercial tool and the number of users it can support.
Define the tools for test management and automation that will be utilized to execute the tests. 
Describe the test approach and tools needed for performance, load, and security testing. 
Mention whether the product is open-source or commercial, as well as the number of individuals it can accommodate, and make suitable planning.
 

## 5. Control
Release management plan with appropriate version history that will make sure test execution for all modification in that release
 
Release Control is a crucial component of the test strategy document. It’s used to make sure that test execution and release management strategies are established in a systematic way. It specifies the following information-
Different software versions in test and UAT environments can occur from unplanned release cycles. 
All adjustments in that release will be tested using the release management strategy, which includes a proper version history. 
Set up a build management process that answers questions like where the new build should be made available, where it should be deployed when to receive the new build, where to acquire the production build, who will give the go signal for the production release, and so on.
 
 
## 6. Riesgos
List all risks that you can estimate
Give a clear plan to mitigate the risks also a contingency plan
 
Risk Analysis is the next section of the test strategy paper. All potential hazards associated with the project are described in the test strategy document and can become an issue during test execution. Furthermore, a defined strategy is established for inclining these risks in order to ensure that they are carried out appropriately. If the development team is confronted with these hazards in real-time, we establish a contingency plan. Make a list of all the potential dangers. Provide a detailed plan to manage these risks, as well as a backup plan in case the hazards materialize.
 
## 7. Revisión
All these activities are reviewed and signed off by the business team, project management, development team, etc.
Summary of review changes should be traced at the beginning of the document along with an approved date, name, and comment
Review and Approval is the last section of the Testing strategy paper.
When all of the testing activities are stated in the test strategy document, it is evaluated by the persons that are involved, such as:
System Administration Team.
Project Management Team.
Development Team.
Business Team.
Starting the document with the right date, approver name, comment, and summary of the reviewed modifications should be followed.
It should also be evaluated and updated on a regular basis as the testing procedure improves.
