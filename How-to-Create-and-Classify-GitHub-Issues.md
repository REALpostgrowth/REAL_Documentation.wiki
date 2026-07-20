# Purpose

This guide explains how to decide whether a new GitHub issue should be classified as a:

* Bug
* Task
* Feature
* Question

Using the correct issue type helps the team understand what is being requested, assign the right person, set priorities, and track progress across modules and milestones.

All development work may be recorded through GitHub Issues, but every issue must be classified correctly. **Not every issue is a bug.**

# Quick Decision Tree
<img width="927" height="1697" alt="ChatGPT Image Jul 20, 2026, 10_02_44 AM" src="https://github.com/user-attachments/assets/2da07787-142b-44a2-9d00-50a90ee79bd8" />



# 1. Bug
## When to create a bug

Create a Bug when an existing part of the model, code, workflow, or documentation behaves differently from what is expected.

A bug should describe a reproducible problem in functionality that already exists.

Examples
* A module fails when running the agreed baseline scenario.
* A variable is transferred incorrectly between two modules.
* The model produces missing or clearly invalid outputs.
* A function returns a different result from the documented calculation.
* A script works locally but fails in the integrated model environment.
* A recent change breaks functionality that previously worked.
* A scenario parameter is ignored even though it has been implemented.
* Do not create a bug when
* You are requesting new functionality.
* The required behaviour has never been defined.
* You need clarification about how a module should work.
* You are requesting documentation, testing, refactoring, or other planned work.
* The result is unexpected but may be scientifically valid.

In these cases, create a Feature, Task, or Question instead.

# 2. Task
## When to create a task

Create a Task for a concrete and clearly defined piece of work that does not represent an error or a new model capability.

Tasks usually support development, integration, testing, maintenance, documentation, or project coordination.

Examples
* Connect the energy module to the central model workflow.
* Add unit tests for the population module.
* Update the module documentation.
* Refactor repeated data-loading functions.
* Review and merge a pull request.
* Prepare baseline input data.
* Harmonise variable names across modules.
* Add validation checks to an existing workflow.
* Clean generated files from the repository.
* Test all modules before a milestone release.
* Prepare scenario parameter tables for the first paper.

A task should have a clear completion condition and  should describe work that can be marked as complete.

**Avoid vague tasks such as:**

`Improve the model`

**Use a specific task instead:**

`Harmonise population variable names between the demographic and buildings modules`

# 3. Feature
## When to create a feature

Create a Feature when proposing a new capability, model behaviour, scenario option, output, interface, or workflow that does not currently exist.

A feature changes what the model or repository can do.

Examples
* Add a post-growth consumption scenario.
* Introduce a new inequality parameter.
* Add automated scenario comparison plots.
* Allow modules to run independently from the main workflow.
* Add a new climate-damages module.
* Create a configuration file for scenario assumptions.
* Add support for multiple regional aggregation levels.
* Introduce a new model output for material demand.
* Add automated integration testing through GitHub Actions.

## Feature versus task

Use a Feature when deciding or designing a new capability.

Use a Task when the capability has already been agreed and the remaining work is a defined implementation step.

**For example:**

`Feature: Add a sufficiency scenario to the model`

After approval, this feature may be divided into tasks such as:

`Task: Add sufficiency parameters to the scenario configuration`
`Task: Implement sufficiency assumptions in the buildings module`
`Task: Add tests for the sufficiency scenario`
`Task: Document the sufficiency scenario`


# 4. Question
## When to create a question

Create a Question when clarification, discussion, or a decision is needed before a bug, task, or feature can be properly defined.

Questions should not automatically be treated as development work.

Examples
* Which module should calculate household energy demand?
* What unit should be used for material-flow outputs?
* Should the baseline scenario use national or regional population projections?
* Is this behaviour intentional?
* Which scenarios are required for the first paper?
* Who is responsible for maintaining a shared dataset?
* Should this variable be passed between modules or calculated centrally?
* Is a proposed change compatible with the agreed architecture?
* Questions that result in work

## Once a question has been answered:

1. Close the question if no further work is required.
2. Convert the outcome into a task if concrete work is needed.
3. Create a feature if a new capability has been agreed.
4. Create a bug if the discussion confirms that existing behaviour is incorrect.

The question and the resulting issue should reference each other.

## GitHub Discussions or Issues

When GitHub Discussions is enabled, general questions and open-ended design discussions should preferably be posted there.

**Do not use a GitHub Issue for a question; during bi-weekly triage, we will create the related issue if needed.**

# Before Creating an Issue

Before opening a new issue:

1. Search existing open and closed issues.
2. Check whether the issue has already been reported.
3. Review the relevant module documentation.
4. Confirm that the issue belongs to this repository.
5. Collect enough information for another developer to understand it.
6. Remove passwords, access tokens, confidential data, and personal information.
7. Select the correct issue type.

If a related issue already exists, add relevant information there rather than creating a duplicate.

# Selecting the Correct Type

**1. Do I need clarification?** If yes, create a `Question`.

**2. Is existing functionality demonstrably incorrect?** If yes, create a `Bug`.

**3. Am I proposing functionality that does not currently exist?** If yes, create a `Feature`.

**4. Is this a clearly defined piece of work?** If yes, create a `Task`.

**5. Am I still uncertain?** Create a `Question` first. The team can reclassify it after clarification.

# Closing Issues



An issue should be closed only when its completion condition has been met.

## A bug can be closed when

* The problem has been reproduced or sufficiently diagnosed.
* The fix has been implemented.
* Relevant tests pass.
* The fix has been reviewed.
* The bug no longer occurs in the intended workflow.

## A task can be closed when
* All deliverables have been completed.
* The acceptance criteria are satisfied.
* Relevant documentation has been updated.
* The work has been reviewed where required.

## A feature can be closed when
* The feature has been approved and implemented.
* Associated tasks are complete.
* Tests and documentation are available.
* The feature works in the integrated model.

A feature may also be closed as not planned if the team decides not to implement it. The decision should be documented in the issue.

## A question can be closed when
* A clear answer or decision has been recorded.
* Any resulting bug, feature, or task has been created and linked.


# Examples

## Example 1: Model crashes

The population module crashes when the 2050 input file is loaded, even though the file follows the documented format.

**Classification:** `Bug`


## Example 2: Add a new scenario

The team wants the model to support a scenario with reduced working time.

**Classification:** `Feature`

After approval, implementation may be divided into tasks.

## Example 3: Write tests

The labour module works, but automated tests have not yet been written.

**Classification:**`Task`

The absence of tests is planned work, not necessarily a bug.

## Example 4: Unexpected result

A developer notices that energy demand increases under a sufficiency scenario but does not know whether this is an error or an expected interaction between modules.

**Classification:** `Question`

After investigation, the issue may become a bug if the behaviour is incorrect.

## Example 5: Rename variables

Different modules use different names for the same material variable, and the team has already agreed to harmonise them.

**Classification:** `Task`

## Example 6: New shared interface

A developer proposes creating a shared interface for exchanging scenario parameters between modules.

**Classification:**`Feature`
