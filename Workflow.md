# Issues and Milestones

Issues are used to track which tasks we are working on during the project.
A milestone is composed of multiple issues and will be complete once they are all reviewed and closed.

## Creating and Working on Issues

* Every week, we will aim to complete a number of issues contained in a milestone. E.g. Milestone 1 will run from 07/02/2017 - 14/02/2017 and be composed of x issues.
* New issues can be created at any time and added to the **Backlog**, though the majority of these will be written together during meetings.
* During weekly meetings we will assign issues for the next milestone - these can then be moved from **Backlog** to **Ready**.

## Labels

Issues should be assigned one of the following labels:

* **Bug** - An issue is assigned this label if it is describing undesired behaviour which is to be fixed.
* **Enhancement** - An issue is assigned this label if it is improving an existing feature.
* **Feature** - An issue is assigned this label if it is implementing a standard described feature.
* **Reviewed** - An issue is assigned this label if it has been reviewed by another team member and is ready for a Pull Request to be created for it.
* **Merged** - An issue is assigned this label if its Pull Request has been accepted and it has been merged with master. It can not be closed.

## Swimlanes

In the project tab, issues/cards can be placed in the following lists/swimlanes:

* **Backlog** - This swimlane contains issues/cards which are unassigned.
* **Ready** - This swimlane contains issues/cards which have been assigned to someone but are not actively being worked on.
* **In Progress** - This swimlane contains issues/cards which are currently being worked on.
* **Review** - This swimlane contains issues/cards which have been finished but need to be reviewed before merging.
* **Complete** - This swimlane contains issues/cards which are finished and are ready to merge, after which the ticket will be closed.


# Branches and Merging

In order to effectively use Git, each separate issue should be worked on in its own separate branch.

## Branch Names

The branch name should be short but describe the issue it is related to, prefixed with the issue label:

E.g. features/tcp-server or bugs/query-deadlock.

## Merging

The **master** branch will only contain reviewed and tested code to ensure that bug-free branches can be made from it. It has therefore been protected and the following procedure must be followed for a merge:

* Once an issue has been resolved and it has been moved to the **Review** swimlane, a **Pull Request** can be opened.
* The code will then be checked by another team member and will either be accepted, where the **reviewed** label is assigned to it and it is moved to the **Complete** swimlane, or denied due to extra work being required, where it is moved back to the **In Progress** swimlane.
* Once the pull request has been accepted, the branch will be merged with master and the issue is assigned the **merged** label and closed.