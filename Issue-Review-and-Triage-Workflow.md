# Overview

Any project member can create a GitHub Issue at any time.

When creating an issue, the author should classify it as a Bug, Task, Feature, or Question using the issue classification guide. The author should also provide enough information for the team to understand the request, identify the affected module, and determine the next steps.

The initial classification reflects the author’s best judgement. It may be changed later during triage.

# Workflow
<img width="864" height="1821" alt="ChatGPT Image Jul 20, 2026, 09_55_33 AM" src="https://github.com/user-attachments/assets/f098d161-f5b6-448d-97f9-6e50dbaeb4aa" />


# 1. Creating an Issue

Anyone in the project can create an issue when they identify:

* A problem in the model or repository
* A piece of work that needs to be completed
* A proposal for new functionality
* A question that requires clarification or a team decision

The issue author should:

* Select the most appropriate issue type.
* Write a clear and specific title.
* Complete the relevant issue template.
* Identify the affected module or model area.
* Link related issues, pull requests, or documentation.
* Indicate whether the issue appears urgent or blocks other work.

New issues should initially receive the label:

`needs-triage`

Issues should not be left unclassified. However, the Coordination Team may change the issue type if another category is more appropriate.

# 2. Biweekly Triage by the Coordination Team

Every two weeks, the Coordination Team will review all issues created since the previous triage round, as well as relevant older issues that remain open.

Triage means reviewing each issue and deciding what should happen next.

During triage, the Coordination Team will:

## Verify the issue
* Confirm that the description is sufficiently clear.
* Check whether the issue can be reproduced or understood.
* Request missing information when necessary.
* Check whether the issue already exists.
* Link duplicate or related issues.
## Confirm the classification
* Confirm whether the issue is a Bug, Task, Feature, or Question.
* Reclassify the issue when necessary.
* Separate issues that contain several independent requests.
## Identify responsibility
* Assign the issue to the responsible developer or team.
* Identify the affected module.
* Involve the Architecture Team when the issue affects multiple modules or the overall model structure.
* Involve the Coordination Team when the issue concerns milestones, scenarios, documentation, or project priorities.
## Assess priority

The Coordination Team will determine whether the issue is:

* Urgent
* High priority
* Medium priority
* Low priority

Priority should consider:

* Whether the issue blocks model execution
* Whether it affects multiple modules
* Whether it compromises scientific results
* Whether it is required for an upcoming milestone
* Whether it affects scenarios for the first paper
* Whether other developers depend on its resolution
* Whether a temporary workaround exists
## Review status

Throughout its lifecycle, an issue may receive one or more workflow labels that indicate its current state. These labels help the team understand what action is required next.

## Review completed or inactive issues

During triage, the Coordination Team will also:

* Close issues that have been completed.
* Confirm that the completion criteria have been met.
* Close duplicate issues and link them to the original issue.
* Close questions once an answer or decision has been documented.
* Close features that the team has decided not to implement as not planned.
* Follow up on issues that have had no activity.
* Reassign issues when responsibilities have changed.

An issue should not be closed simply because a pull request has been opened. It should be closed after the work has been merged, reviewed, and tested where applicable

# 4. Discussion in the Modelling Circle

Open issues that require broader discussion will be brought to the Modelling Circle.

The Modelling Circle is the main space for discussing:

Urgent bugs
Issues that block other developers
Cross-module integration problems
Architectural decisions
Scenario implementation questions
Scientific assumptions
Conflicting module requirements
Features that affect several parts of the model
Issues required for an upcoming milestone or paper

The Coordination Team should prepare a short list of issues for discussion before each Modelling Circle.

Priority should be given to issues that are:

* Urgent
* Blocking development
* Affecting several modules
* Affecting the validity of model results
* Required for the next milestone
* Unable to be resolved by one developer independently

Each issue discussed during the Modelling Circle should have a clear outcome recorded in GitHub, such as:

* Decision taken
* Responsible person assigned
* Next action identified
* Deadline or milestone agreed
* Additional task created
* Issue closed
* Issue postponed with an explanation

Decisions should be documented directly in the relevant issue so that team members who were not present can understand the outcome.

# 5. Urgent Issues Between Triage Rounds
Developers should not wait for the next biweekly triage when an issue:

Prevents the model from running
Blocks several developers
Produces incorrect scientific results
Affects an imminent milestone
Creates a risk of data loss
Breaks the main branch
Prevents integration or testing

The issue should be created immediately and marked:

`priority: urgent`

The developer should also notify the Coordination Team directly and add the issue to the agenda of the next Modelling Circle when broader discussion is required.

The Coordination Team may triage urgent issues before the regular biweekly review.

# 7. Responsibilities
## Issue author

The issue author is responsible for:

* Selecting an initial issue type
* Providing sufficient information
* Responding to clarification requests
* Adding evidence and relevant links
* Updating the issue when circumstances change
## Coordination Team

The Coordination Team is responsible for:

* Conducting the biweekly triage
* Confirming issue classification and priority
* Assigning responsible developers or teams
* Managing milestones and dependencies
* Identifying issues for the Modelling Circle
* Closing completed, duplicated, or obsolete issues
* Ensuring that decisions are documented
## Assigned developer

The assigned developer is responsible for:

* Confirming that the issue is understood
* Updating the issue status
* Linking relevant branches and pull requests
* Reporting blockers
* Implementing and testing the solution
* Documenting the outcome
* Informing the Coordination Team when the issue is ready to close
## Architecture Team

The Architecture Team should be involved when an issue:

* Affects multiple modules
* Changes shared interfaces
* Changes the central model workflow
* Introduces new dependencies
* Modifies shared data structures
* Has significant implications for integration

