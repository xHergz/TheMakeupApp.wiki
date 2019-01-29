# GitFlow
We will use the GitFlow strategy. This strategy makes things like parallel development and collaboration easier. The main idea of this strategy is to have a dedicated branch (master) that only contains code that is released. Released does not mean production necessarily but it does mean that any point on the master branch will be tagged with a version number and can be taken as is and deployed to either a testing or production environment. [Read more about GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html).
## Branches
Branches should be named in all lower case letters using a dash for spacing.
### master
This branch will only contain code that has been reviewed and tested. Each commit on this branch will be tagged with a new version number and be able to be deployed as is.
### development
This branch will contain all the completed features that are in development.
### feature-branches
These branches will be created from development for each feature (most likely a single 'issue' on GitHub).

**Important:** Before you create a `feature-branch`, make sure you pull the latest code down from `development`. When you are ready to push a `feature-branch` to the remote repo, pull the latest from `development` again and perform a rebase with `development` on your `feature-branch`. This will take the `development` branch you started with, apply any new changes that you just pulled from `development`, and then apply the changes you made in your `feature-branch`. This will allow you to fix conflicts locally rather than on the remote repo.
## Example
Imagine I want to complete the work for adding the table Test_Table to the database. These are the steps I would take to follow the GitFlow workflow.
1. Switch to the `development` branch
2. Pull the latest `development` branch code
3. Create the branch `add-test-table` from `development`
4. Complete the work for Test_Table and commit it to `add-test-table`
5. Switch back to `development` and pull the latest code
6. Switch back to `add-test-table` and rebase `add-test-table` on `development`
7. Resolve any conflicts locally
8. Push `add-test-table` to the remote repo
9. Create a pull request for my new code to be merged into `development`
10. Complete the pull request and delete `add-test-table` (remote and local)
11. Switch to `development` and pull the latest code