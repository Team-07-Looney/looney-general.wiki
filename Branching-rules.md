# Branching model
We will be using the GitFlow branching model

<img width="769" alt="image" src="https://github.com/v-stamenova/project-looney/assets/77020646/31b4e4d3-7fc4-4e14-8f3b-e325b4cfe8b7">

# Branches
## Forever branches
* Main
* Development

## Temporary branches
### Based on the branching model
* Feature - to develop new features that branches off the development branch 
* Release - help prepare a new production release; (from the development branch and must be merged back to both development and main)
* Hotfix - hotfix branches arise from a bug that has been discovered and must be resolved as soon as possible. Most of the time it is "quick and dirty" and can cause technical debt
### Our own to make it more specific
* Bugfix -  branches arise from a bug that has been discovered and must be resolved UNLIKE the hotfix - it's not an urgent one. Most likely in `development` since it's not urgent. Branches off from development branch
* Rework/Refactor - branches that arise because of technical debt
* Test - branches for experimenting safely on them

# Naming conventions
All temporarily branches must be in the format: `<category/reference/description-in-kebab-case>`
## Category
The category references the type of development that the developer is going to do in the branch. It is based on the temporary branches.

Example: 
* Developer wants to create second factor authentication - **feature**
* Developer wants to fix bug in production - **hotfix** 
* Developer wants to fix bug in development - **bugfix**

## Issue
The issue references the issue/user story/ticket number that is linked to whatever the developer is going to work on.

Example: 
* `feature/issue-123`
* `bugfix/issue-235`

## Short description
Get 

Example: 
* `feature/issue-123`
* `bugfix/issue-235`

More details:
<img width="769" alt="image" src="https://github.com/v-stamenova/project-looney/assets/77020646/63e82c60-7d18-4c87-8bc4-8dc0a97787e1">
