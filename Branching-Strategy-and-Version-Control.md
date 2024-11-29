Explains the team's branching model, supporting collaborative development, feature releases, version management, and hotfix scenarios.

# 1. pull-requests
## 1.1 pull-requests are used to add new software to the main repository
_Author: Nicole_
<br>
Everyone works in their own branch and once they are ready with their feature they create a pull request that is then accepted by a person from the team and merged with the main.

# 2. branching model
## 2.1 a branching model exists that supports collaboration between team members
_Author: Nikol_
<br>
Main Branch (main):<br>
The main branch is the stable version of our project that always contains production-ready code.<br>
We ensure that only thoroughly tested and reviewed code is merged into main.<br>
Development Branch (develop):<br>
The develop branch is the integration branch where new features are merged after they have been reviewed and tested.<br>
It serves as the base for feature development and contains the latest implemented features.<br>
Feature Branches (feature/{feature-name}):<br>
Each team member creates a separate feature branch to work on a specific feature or task.<br>
These branches are named descriptively (e.g., feature/user-authentication).
This helps isolate new features, ensuring that multiple developers can work on different features simultaneously without interfering with each other’s code.<br>
Workflow:<br>
Creating a New Feature:<br>
Developers create a new branch from develop for each new feature they are working on (feature/feature-name).
Collaboration:<br>
Developers can push their feature branches to the remote repository to share their work and receive feedback from other team members.<br>
Merging:<br>
Once a feature is complete and has been reviewed, it is merged back into the develop branch.<br>
Release Preparation:<br>
When all features for a release are ready, they are merged into main after comprehensive testing, marking a new release.<br>

Frontend branches:<br>
Backend branches:<br>

# 2.2 the branching model supports multiple feature development
_Author: Luyue_
<br>
We use the Git branching model to develop different features, and each feature has its own independent branch. During the first sprint of our project, I created two branches for developing different features: one is called ‘feature/display-the-recipes’, and the other is called ‘feature/favorite-recipes-collection’.<br>
feature/display-the-recipes: After recommending recipes based on ingredients in the pantry, this feature allows the user to click and view the details of a specific recipe. For steps that require timing, users can use the application's built-in timer.<br>
feature/favorite-recipes-collection: Users can click the heart icon next to the recipe title to add the recipe to their favorite recipe list on the recipe detail page. The heart icon will turn solid. If the user clicks the heart icon again, the recipe will be removed from the favorites list, and the heart icon will turn back to empty. This feature integrates with the backend microservice and database to provide basic CRUD functionality for managing favorite recipes.<br>
After completing the features, the branches were merged into the main branch through Pull Requests. Using the branching model helped us avoid code conflicts while developing different features and ensured code quality.<br>
Git history screenshot:<br>
GitHub repository screenshot:<br>

# 2.3 the branching model supports multiple releases	
_Author: Rado_
<br>
We use a Git branching model that enables us to manage multiple releases effectively. We maintain a stable main branch, which always contains deployment-ready code. Alongside the main branch, we use dedicated release and feature branches that serve as a workplace for every group member, using which we can control multiple different development paths. <br>
Each release and feature branch is created from the main branch and always needs to be up-to-date with the latest stable release. These branches allow us to isolate feature-specific changes and perform thorough testing before integrating them into the main branch. This structure ensures that we can continue development in parallel while preparing a stable version for deployment.<br>
For example, during the first sprint, we created multiple release branches named feature/feature-name for our individually divided features and functionalities. After completing the necessary tests and quality checks, these branches were merged into the main branch. Future updates followed a similar process, with new features being developed in separate branches and then merged into the main branch.<br>
By using this branching model, we can work on multiple different aspects of the web-application, ensuring smooth and fast development by multiple groupmates at the same time. We are also able to roll-back to older version of the application, in case something disastrous happens to the main branch.<br>

# 2.4 the branching model supports a hotfix scenario (on released software)
_Author: Maria_
<br>
A hotfix is an urgent update to fix a critical issue in a released version of the software. Hotfixes are created directly from the main or master branch, bypassing the usual feature and release cycle. Once the fix is implemented, it is applied both to the live production branch and merged back into the main branch to ensure it remains part of ongoing development.<br>

Start the Hotfix Branch which is created from the main branch.<br>
Implement and Commit the Fix.<br>
Test the Fix.<br>
Merge the Hotfix.<br>
Tag the New Version<br>
Delete the Hotfix Branch<br>

# 3. Other branching models / workflows
## 3.1 Other branching models / workflows are useful as well but did not fit the teams way of working (elaborate on the differences)
_Author: Serhii_
<br>
At the start of Sprint 0, our team used a single main branch where developers created their own feature branches. This approach led to frequent merging conflicts at the end of the sprint, disrupting our workflow.<br>
To improve this, we introduced a develop branch, serving as an intermediary between feature branches and the main branch. This allowed us to resolve conflicts in a controlled setting before merging into the main branch.<br>
This new strategy minimized conflicts and streamlined our process, ensuring that only conflict-free code is pushed to production at the end of each sprint. This change has made our development process more efficient and aligned with our team's workflow.<br>
