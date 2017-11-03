# Contributing
### Development
All dev efforts within the Indecision Plaza application should now be completed **iff** there is an issue within the [Application Development Project](https://github.com/lshadler/indecision-plaza/projects/1)'s backlog that outlines and tracks the work. The general development workflow will execute as follows:

1. Within the _Backlog_ column, feature or bug issues will be created and assigned to the appropriate developer(s) accordingly. 
2. Once the assignee has begun their work, they are responsible for moving the issue to the _Dev In Progress_ column. 
3. When the dev work is complete on a feature or bug fix (and if it's significant enough to warrant a review), the issue must then be moved to the _In Review_ column for a formal review process. In this state, the developer is responsible for adding reviewers as assignees to the issue.
4. If a feature or fix is ready for test, the developer must move the issue to the _Ready To Test_ column and assign an additional developer to the issue as the tester.
    * If an issue exists within _Ready to Test_ without an assignee different from the original developer, any team member may assign themselves to the issue to test and complete the issue's lifecycle.
5. Once an issue has been approved and tested, it can be merged into the master branch.

### Test

1. When a developer (or tester) is assigned an issue within the _Ready To Test_ column, they are officially responsible for following up on the issue.
    * If there is a reproducible defect, then the tester must close the issue and create a new issue with the bug label and a comment explaining the bug. Reproduction steps always help.
    * If there are no known issues with the development, then the tester must move the issue to the _Completed_ column in the project.