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

## 3.1 Other branching models/workflows are useful as well but did not fit the teams way of working (elaborate on the differences)

### Classic GitFlow
This model might be less suitable for your team as it introduces an additional layer of complexity with a dedicated release branch, which your current approach avoids.

### GitHub Flow
Designed around the main branch. All changes start from the main branch in the form of feature branches and are merged back into main after code review. This means not having a distinct and clear indication of when a particular version of the software is officially released. 

### Trunk-Based Development
Short-lived branches (or directly commit) to a single branch called trunk, main, or master. The main advantage is rapid integration, but this model often relies on continuous integration and doesn't inherently define clear release points. A lot of merge issues as well

# 2. Pipelines/Actions
## 1.1 A suitable development pipeline is chosen for the application
???

## 1.2 The build process is automatically triggered on push

<img width="198" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/2e9be522-d132-481c-a723-114ad80be7f0">


