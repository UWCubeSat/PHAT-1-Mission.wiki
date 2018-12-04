# GitHub Repo Conventions for PHAT-1
## 1. Introduction:
1.0.1. Here at the Husky Satellite lab, we use git for managing our codebase as multiple people contribute to it at the same time.
## 2. Contents:

1. Intro

2. Contents

3. Repo Structure

3.1. Folder Structure

3.2. Branch Structure

## 3. Repo Structure:
3.0.1. The will be one primary git repository for PHAT-1. All software-related documentation, issues, and planning will be in that repository.
3.0.2. The origin copy of the repository will be on Github, in a project called “PHAT-1 Mission” in the organization UW CubeSat, hosted on Github, at this URL: https://github.com/UWCubeSat/PHAT-1-Mission. Members will pull from, push to, and create merge requests on this remote.
### 3.1. Folder Structure:
3.1.0.1. At the root, there will be a folder called “teams” a folder called “ground,” and a folder called “flight-sw.”
#### 3.1.1. Teams folder
3.1.1.1. The teams folder can be used at each sub team's discretion, for any files they feel should be version controlled through git. Teams should not track files that are more than several megabytes in size, nor should they make an excessive number of copies of files, as Github has a 1GB soft limit on repo size.
#### 3.1.2. Ground Folder
3.1.2.1. The ground folder should be used for the code that is used to drive the ground station.
#### 3.1.3. Flight Software Folder
3.1.2.1. The flight software folder is used for the code that will eventually run the satellite.

3.1.2.2. This folder will further contain subfolders, one for the software platforms called “platform”, and one for the software applications called “modules”

3.1.2.3. The platform folder will contain the platform software for each hardware platform we target on the balloon. For instance, if we are targeting MSP430s and Raspberry Pis, we would have a folder called msp-430 and a folder called rpi. Software components that may be necessary for multiple components in the satellite (such as code to interact with the bus) will be put here. Even if there is only one of a type of hardware platform, the platform folder should still be used as if there were multiple of that type. This will make the code easier to extend to future missions.

3.1.2.4. The modules folder will likely have one folder per module, as well as test modules. The folder names should be named ss_modulename, and modules used for testing purposes (that will not correspond to modules on the satellite) should be named test_modulename.

### 3.2. Branch Structure:
3.2.0.1. There will be three primary branches for the repository: master, develop and functional/ops. The remaining branches will be in the feature/\*, functional/\* and teams/\*
#### 3.2.1. Master Branch
3.2.1.1. The Master Branch will be the default branch of the repository, and the most protected branch. This branch should contain progress conservatively with the least amount of bugs, a safe “checkpoint.” we can go back to if something goes wrong. People cannot commit directly to master, and must pull request. Leads should be the only people merging those merge requests to master.
#### 3.2.2. Develop Branch
3.2.2.1. The Develop Branch will be the most active branch, keeping track of our overall progress, and should generally be in a working condition. While this branch is not protected, people SHOULD NOT commit directly to develop, but rather pull request. Any other member can approve and merge a request into master, UNLESS there is a merge conflict, at which point the owner of the file(s) in question should assist with the merge.
#### 3.2.3. functional/ops Branch
3.2.3.1. This is a protected branch that will have a completely safe configuration for flight. Merge requests are a must, and multiple subteam leads very familiar with operations should be the only ones approving and merging requests to ensure that no breaking changes get pushed.
#### 3.2.4. feature branches
3.2.4.1. Most of your direct ground/flight software commits will be to feature branches. These will be named feature/*. This subdirectory will help us reduce root level branches.
#### 3.2.5. functional branches
3.2.5.1. Branches that have features that require continuous development and integration will go here. (dbcdev from DubSat1 would be an example) These will be named functional/*. This subdirectory will help us reduce root level branches.
#### 3.2.6. teams branches
3.2.6.1. Most non-code commits will be to teams/* branches. This subdirectory will help us reduce root level branches.
#### 3.2.7. Branch Deletion
3.2.7.1. We may delete branches whose heads have been merged into other branches (except for functional/*, develop, and master)
3.2.7.2. Avoid keeping branches around with hanging commits for longer than they need to be, as that practice tends to clog up the tree.
