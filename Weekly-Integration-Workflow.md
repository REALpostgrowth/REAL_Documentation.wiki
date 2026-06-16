## Purpose

This page explains how module owners should participate in the weekly integration process.

The goal is to keep the `main` branch stable, functional, and up to date while allowing each module team to continue development in separate branches. The weekly integration process gives the team a predictable rhythm for submitting, reviewing, testing, and merging changes.

## Roles

### Module Owner

A module owner is responsible for the development and maintenance of a specific model module.

Module owners are expected to:

- Develop changes in a separate branch.
- Open pull requests when their changes are ready.
- Describe what changed and which model parts are affected.
- Test their module before requesting integration.
- Respond to review comments or integration issues.
- Help resolve conflicts involving their module.

### Integration and Release Coordinator

The Integration and Release Coordinator is responsible for organizing the weekly integration process.

The coordinator is expected to:

- Review pull request readiness.
- Check for conflicts with `main`.
- Coordinate communication between module owners.
- Merge approved pull requests.
- Run integration checks.
- Track unresolved issues and blockers.
- Send a weekly status update.

The coordinator does not replace module ownership. Module owners remain responsible for the correctness of their own module.

## Weekly Schedule

###   Thursday: Pull Request Submission Deadline

Module owners should submit pull requests before Thursday evening.

Pull requests submitted after the deadline may be moved to the following integration cycle unless they are urgent.

###  Friday Morning: Integration Window

The coordinator reviews submitted pull requests, checks whether they are ready, merges approved changes, and runs integration checks.

### Friday Afternoon: Weekly Status Update

The coordinator sends a short status update to the team summarizing:

- Pull requests merged.
- Pull requests still pending.
- Open issues or blockers.
- Current status of the `main` branch.
- Actions needed before the next integration cycle.

## Step-by-Step Guide for Requesting a Pull Request

A pull request can only include changes that have been committed to Git and pushed to GitHub.

If changes are only saved locally on a computer, GitHub cannot see them. Module owners must commit and push their branch before requesting integration.

### Step 1: Make Sure You Are on Your Development Branch

Check your current branch:

```bash
git branch
```
If needed, switch to your development branch:
```bash
git switch dev-your-module-name
```
Example:
```bash
git switch dev-AFOLU
```
### Step 2: Update Your Branch With the Latest main

Before requesting integration, update your branch with the latest stable version:
```bash
git fetch origin
git merge origin/main
```
If there are conflicts, resolve them locally before continuing.

### Step 3: Check Which Files Changed
After making your changes, check what Git sees:
```bash
git status
```
Review the changed files carefully.
Do not include temporary files, cache files, or unrelated generated outputs unless they are intentionally part of the change.

### Step 4: Stage the Files You Want to Include
Stage only the files that should be part of the pull request:
```bash
git add path/to/file.py
git add path/to/another_file.csv
```
Avoid blindly adding everything unless you are sure all changed files belong in the pull request:
```bash
git add .
```
### Step 5: Commit Your Local Changes
Create a commit with a clear message:
```bash
git commit -m "Update transport module demand calculation"
```
Good commit message examples:
```bash
git commit -m "Fix labour module output formatting"
git commit -m "Add buildings energy demand scenario"
git commit -m "Update industry production capacity inputs"
```
### Step 6: Push Your Branch to GitHub
Push your development branch:
```bash
git push origin dev-your-module-name
```
Example:
```bash
git push origin dev-transport
```
If this is the first time pushing the branch, Git may suggest a command like:
```bash
git push --set-upstream origin dev-your-module-name
```
You can also run:
```bash
git push -u origin dev-your-module-name
```
### Step 7: Open the Pull Request on GitHub
Go to the repository on GitHub:

Go to the Pull requests tab.
Click New pull request.
Set the base branch to: `main`
Set the compare branch to your development branch: `dev-your-module-name`
Click Create pull request.
### Step 8: Complete the Pull Request Description
The pull request should include:
* Summary of changes.
* Reason for the change.
* Affected module or modules.
* Affected inputs, outputs, or scenarios.
* Tests or manual checks performed.
* Related issues, if any.
* Known limitations or remaining concerns.
### Step 9: Add the Correct Label
* If the pull request is ready for weekly integration, add: `ready-for-integration`
* If it still needs work, add: `needs-fixes`
* If it is blocked by a conflict, missing decision, or dependency, add: `blocked`
* If it needs review from another team member, add: `needs-review`
### Step 10: Request Review
Request review from the relevant person, module owner, or integration coordinator.
Once the pull request is reviewed, approved, and integration checks pass, it can be merged into main.

### Step 11: Respond to Review or Integration Feedback
If the coordinator, the module owner should respond before the Friday integration window when possible.
Common requested fixes may include:
* Updating the branch with the latest `main`.
* Resolving merge conflicts.
* Adding missing documentation.
* Explaining output changes.
* Fixing execution errors.
* Clarifying affected modules.

### Step 12: Support Conflict Resolution
If the pull request conflicts with another module or with `main`, the module owner is responsible for helping resolve the conflict.
Minor conflicts may be handled by the coordinator.
Major conflicts should be resolved by the relevant module owners.

## Pull Request Readiness Checklist
Before marking a pull request as `ready-for-integration`, confirm that:

* The branch is up to date with main.
* The model or module runs locally.
* Relevant tests or manual checks have passed.
* Expected outputs are generated.
* Changed inputs, outputs, or assumptions are documented.
* The pull request description is complete.
* Related issues are linked.
* No temporary files, cache files, or unnecessary generated files are included.
* Known limitations are clearly described.

## Definition of Done
A module contribution is considered ready to merge when:
* The code executes successfully.
* The relevant module owner has tested the change.
* Documentation has been updated where needed.
* The pull request has been reviewed where possible.
* Any requested changes have been addressed.
* Integration checks do not reveal blocking issues.
* The coordinator confirms that `main` will remain stable after merge.

## Weekly Status Update Template

Every friday a Weekly Status Update Template will be send out inluding the following information: 

```bash
# Weekly Integration Update

## Main Branch Status

Stable / Stable with known issues / Blocked

## Merged This Week

- PR #...

## Pending Pull Requests

- PR #...: awaiting fixes
- PR #...: awaiting review
- PR #...: blocked by conflict

## Open Issues and Blockers

- Issue #...: responsible person, current status

## Integration Notes

- Main changes in model behavior
- Affected modules or outputs
- Scenarios that should be checked by module owners

## Actions for Next Week

- ...
```


