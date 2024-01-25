# Grading Criteria
## 1. Branching
_Achieve manageability of your software project releases by choosing a branching model and corresponding workflow._

<img width="523" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/ffba53b9-a259-486b-a76a-4a4856e47c73">

## 2. Pipelines/Actions
_Design a deployment pipeline that runs a[n existing open source] software application and generates an automatic build._

<img width="524" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/463c92e2-266b-46a4-9039-9b736664b9aa">

## 3. Releasing
_Proof your solution by performing a complete release from a change in code that generates corresponding executables executing all the steps of a release management cycle._

<img width="527" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/6927c0c6-9b85-40f8-8d84-2f1d9af31059">

## 4. Testing
_Guarantee software quality by enabling quality tools and executing unit tests._

<img width="518" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/c3312041-7e16-4ca2-9ca1-8e2ef0e590da">

# 1. Branching
## 1.1 Pull-requests are used to add new software to the main repository
[Closed PRs](https://github.com/Team-07-Looney/looney-general/pulls?q=is%3Apr+is%3Aclosed)

[Documentation on PRs](https://github.com/Team-07-Looney/looney-general/wiki/Branching-rules#merging-and-pull-requests)

<img width="904" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/b4856869-e942-4e3a-bf3d-0928c0702c11">

## 2.1 A branching model exists that supports collaboration between team members
We're using slightly modified version of GitFlow - the same model, without having a release branch.
A new merge in `main` acts as a release.

[Documentation on Branching model](https://github.com/Team-07-Looney/looney-general/wiki/Branching-rules#branching-model)

Part of the tree
<img width="739" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/b79a8b99-f645-4039-8a93-c0ac639dc10e">

## 2.2 The branching model supports multiple feature development
Refer to the point above - point 2.1

## 2.3 The branching model supports multiple releases
Since `main` acts as a release, every time `development` is merged in `main`, the merge commit is tagged and marked as release.
[Link to releases](https://github.com/Team-07-Looney/looney-general/releases)

<img width="509" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/c62d06ab-f7b2-40b2-b46b-9a51516107b1">

## 2.4 The branching model supports a hotfix scenario (on released software)
![image](https://github.com/Team-07-Looney/looney-general/assets/77020646/ce65bea7-9a2e-47e9-92a3-bb9093bc867a)
![image](https://github.com/Team-07-Looney/looney-general/assets/77020646/8c3db2c2-5603-496b-b6ef-5e17aa8c3760)
![image](https://github.com/Team-07-Looney/looney-general/assets/77020646/e9a027a8-e04a-4eb0-81cd-ca94159c30e4)

## 3.1 Other branching models/workflows are useful as well but did not fit the teams way of working (elaborate on the differences)

### Classic GitFlow
This model might be less suitable for your team as it introduces an additional layer of complexity with a dedicated release branch, which your current approach avoids.

### GitHub Flow
Designed around the main branch. All changes start from the main branch in the form of feature branches and are merged back into main after code review. This means not having a distinct and clear indication of when a particular version of the software is officially released. 

### Trunk-Based Development
Short-lived branches (or directly commit) to a single branch called trunk, main, or master. The main advantage is rapid integration, but this model often relies on continuous integration and doesn't inherently define clear release points. A lot of merge issues as well

# 2. Pipelines/Actions
## 1.1 A suitable development pipeline is chosen for the application
<img width="198" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/352389a9-fe13-4a9e-9d83-3d9de4d9eaa7">

## 1.2 The build process is automatically triggered on push
See above - 1.1 A suitable development pipeline is chosen for the application

## 2.1 Developers are informed when a build fails
<img width="517" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/22edd983-27d3-4a45-ad2c-5a45d6a40932">

## 2.2 The development pipeline produces working software
[Building pipeline](https://github.com/Team-07-Looney/looney-general/blob/development/.github/workflows/build.yml) - ran every time there is a push

[Release pipeline - publishing to dockerhub](https://github.com/Team-07-Looney/looney-general/blob/development/.github/workflows/publish.yml) - ran every time there is a release (aka merge with main)

## 2.3 The operation of the pipeline is made clear by means of a UML sequence diagram
![image](https://github.com/Team-07-Looney/looney-general/assets/77020646/36a57665-fbc9-4889-9a2d-4b4c2cfc541f)
![Untitled](https://github.com/Team-07-Looney/looney-general/assets/77020646/8cef2fa4-2825-4085-a1bc-9dded9038aa9)

## 2.4 (Containerization is applied) The software code is packaged, tested and deployed with all the required dependencies e.g. using Docker
Refer to the .yml and the documentation that needs to be updated

## 3.1 Environmental parameters are managed separately
Show that each container has a .env example and that unit testing sets the node env to testing for example
[Environment secrets](https://github.com/Team-07-Looney/looney-general/settings/secrets/actions)

Environment settings
<img width="468" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/b40a0a00-581a-4355-bf4b-948b51593151">


# 3. Releasing
## 1.1 The software is released to the end user
<img width="750" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/9fc87ee1-72d8-4741-b831-e8deaffd32a3">

## 1.2 Every release is based on well formatted user stories
We have a list of issues for every sprint:


<img width="750" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/c35dd2e8-e876-4d76-8990-a29fb6233832">


For every issue, we have a complete user story in the description: 


<img width="900" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/15eeaad0-e9bc-4be4-be7a-6e8d4de0275c">

## 1.3 A sprint planning is being held, and a sprint planning is made
At the beginning of every sprint (usually on Mondays), we held a sprint planning meeting where we would decide what user stories are going to be developed in upcoming sprint and assign them to each of us equally:


<img width="400" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/b946a9b1-2264-4fec-a572-da29db941b52">


At the end of every sprint plan meeting, we would come up with a roadmap that looks like this (our plan for 2nd sprint):
<img width="900" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/f404a611-fe8d-4b5f-abf0-d20858ff7eae">


## 1.4 The new software is smoke tested
At the end of each sprint, we made a release (see 1.1) and held a user testing session with different potential users, who were mainly HZ students from other studies. Every time we prepared a test plan, which we followed throughout testing. During these sessions, users would sometimes encounter minor bugs or issues that we thorougly documented and fixed in the following sprint:


<img width="500" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/97e2dc88-2d08-4600-bb4c-f78df949b37c">


## 2.1 A feature release has been realized
<img width="509" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/c62d06ab-f7b2-40b2-b46b-9a51516107b1">


## 2.2 An overview exists of all released user stories (and in which release)
Every issues contains a user story in its description. Issues are linked to milestones per every sprint. At the end of every sprint - release is made. For, example here is the done list of issues for the sprint 3:


![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/5e7592ea-91ab-4fde-94a8-21708ebb1ab2)


That means that these issues were included in sprint 3 release and user stories can be checked just by looking at the description of a particular issue:


<img width="800" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/38885af5-cf2a-4c5c-b1c0-266c84bef326">


## 2.3 The backlog contains more than 90 items
<img width="500" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/9ad47b79-9c5a-4a6e-a425-387b5a9fd588">

## 2.4 The new software is tested locally (system test)
On every pull request we specify testing path that should be followed by a person who will review this PR. For instance, here is a PR that introduces a new Feature - Map. A testing path in a form of task list was added and followed by the reviewer:
<img width="900" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/1f50f60d-04f3-469c-bf1f-dd48aca46d51">

## 2.5 A release has been rolled-back to an earlier stable version
<img width="800" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/d15c4992-9c1d-4025-945f-c335d22202fb">

## 2.6 A hotfix release has been realized
<img width="800" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/db7e35cc-e291-4827-b1c1-ed33873f8ff2">
<img width="800" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/71547534/5b3c22c6-c993-4766-a2a9-2ea7e1f5e18e">

## 2.7 Project documentation is updated for every release (to support onboarding a new developer/tester)
Every sprint we updated our GitHub Wiki with new information about important functionality and documentation about project itself (e.g. branching model)
## 2.8 The new software is tested with the end user (acceptance test)
As was mentioned in 1.4, we held a testing session every sprint with our end users. Besides finding out new bugs, we would ask testers if the application was appealing for them (from design perspective, functionality, overall feelings etc. Check the image from 1.4 for detailed feedback that we got).
## 3.1 A (release schedule) planning is made for the long run, co-ordinated with the end user and developers
A picture of full roadmap is too big, so it will be separated by sprints.


Sprint 1:
![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/302ef7cd-ba66-4bca-847f-bdf89df0799e)


Sprint 2: 
![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/86ef29ef-8c88-4f1b-810f-98f6a2859ce4)


Sprint 3:
![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/9359be33-f51e-496b-a416-80f8a56be16b)


Sprint 3 release specifically:
![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/2561134b-e56c-4245-b342-6b1463f36ca2)

# 4. Testing
## 1.1 Unit tests are executed locally inside of IDE
Example of executing unit tests of Users MS:


![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/f63d9770-061a-4f9a-a8fb-904872128cc2)

## 2.1 Unit tests are automatically executed inside the development pipeline
[Testing workflow](https://github.com/Team-07-Looney/looney-general/blob/main/.github/workflows/unit-tests.yml)


![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/c9d2a368-b8de-45d0-89d5-1dcddb1ed7ab)


## 2.2 A linter is added to the pipeline and adjusted in accordance to the teams coding standards
[Linting workflow](https://github.com/Team-07-Looney/looney-general/blob/development/.github/workflows/eslint-check.yml)


[ESLint config](https://github.com/Team-07-Looney/looney-general/blob/main/backend/users/code/.eslintrc.json)


![image](https://github.com/Team-07-Looney/looney-general/assets/71547534/4cf61847-b47e-4707-b39d-7a8f995c0485)


## 2.3 An advanced static code analysis tool is run by the CI pipeline reporting code metrics such as: code smells, cyclomatic complexity, code coverage
<img width="695" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/a33e8f7a-52d2-4eea-be16-2d6bfd453736">


## 3.1 Every sprint, the code coverage is increased, proven with output of metric tools
### Sprint 1 - 0% coverage throughout all microservices

### Sprint 2 - MS Users 57% coverage:
<img width="499" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/abe23de7-59f8-4391-9fab-4862bbe22f08">

### Sprint 3 - MS Users 88% coverage | MS Moods 67% coverage
<img width="302" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/6b8c6afc-8547-4ebb-a769-c21c2284a25d">
