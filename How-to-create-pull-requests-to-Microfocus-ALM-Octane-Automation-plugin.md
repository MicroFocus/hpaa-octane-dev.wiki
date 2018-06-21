# Contributing code changes

Any pull request opened to the Microfocus Jenkins Automation Plugin ALM Octane part must follow the following rules:

1. All pr's should be made on the octane-dev-latest branch if not discussed diffrently
2. PR owner must follow that all build checks : codacy and appveyor should pass
3. All code review issues should be fixed by pr owner before pr merge
4. A proper jenkins issues must be created on the Jenkins issue tracker : https://issues.jenkins-ci.org , please see ["How to create jenkins issue"](https://github.com/MicroFocus/hpaa-octane-dev/wiki/Create-jenkins-issue)
5. PR description should be formated in the following way:

bullet - [Description (JIRA-# defect/user story Octane-#)](Link to jira issue)

### Code style
The code should be complaint with the following code style:

- Any new functions should be documented
- Any new file /class should contain copyright notice + class documentation (general purpose and usages)
