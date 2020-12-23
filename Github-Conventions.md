We are using Git branching as our workflow. The following are the main branches/branch types that are used:
 - `master`: This contains the code for the working website. This is a protected branch and no commits/pushes should be done to this branch.
 - `develop`: This is the development branch where all the code will be pushed/merged to. Developers will base all their branches on this one (except for hotfixes).
 - Feature branch: This type of branch is used for adding new features. A feature branch is always linked to issue number(s). Naming convention:
   * `feat/<issue_num>[-<issue_num>-...]/<app_name>/<user_name>` - `<user_name>` can be name of developer for easier identification. If the feature is not app specific, use `general` for `<app_name>`.
      - Example: `feat/1/events/user`
      - Example: `feat/1-2-3/general/user`
 - Bug fix branch: This type of branch is used to fix bugs and is always be linked to issue number(s). Naming convention:
   * `bug/<issue_num>[-<issue_num>-...]/<app_name>/<user_name>` - `<user_name>` can be name of developer for easier identification. If the feature is not app specific, use `general` for `<app_name>`.
      - Example: `bug/1/events/user`
      - Example: `bug/1-2-3/general/user`
 - Hotfix branch: This type of branch is used to fix bugs in the master branch directly. This is the only branch that is allowed to be based on the master branch. Naming convention:
   * `hf/<issue_num>[-<issue_num>-...]/<app_name>[-<app_name>-...]/<user_name>` - `<user_name>` can be name of developer for easier identification. If the feature is not app specific, use `general` for `<app_name>`.
      - Example: `hf/1/events/user`
      - Example: `hf/1-2-3/general/user`
 - Release branch: This type of branch is used when releasing a version to the master branch. The develop branch is branched into a release branch and after all tests/review are complete, is merged to master branch with a tag. Naming convention:
   * `release/v<version_num>` - `<version_num>` starts from `0.0`, with the number after the decimal point changing based on hotfixes.
      - Example: `release/v0.0`
      - Example: `release/v1.2`

**Issues need to be maintained for every small issue/discussion** to maintain proper workflow and collaboration. Maintain labels in issues as much as possible for ease of search and setting priorities. Additionally, link issues to projects as much as possible to keep better track of the progress of the project.