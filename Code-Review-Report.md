# Release 1
## [#78 - tsk10403 display building info](https://github.com/benjaminsunliu/ConUMap/pull/78)
The first part of the review was mostly refactoring, changing variable names, importing unified styles instead of hard-coding them, whereas the second half of the review was spent fixing a crash that only happens on IOS and collaborating to fix it.

## [#76 - Extra Building Info](https://github.com/benjaminsunliu/ConUMap/pull/76)
This PR was about sharing the building information data format amongst our team members and making sure we all agree on it. Some other inconsistencies and potential problems were also addressed such as typos in field names and security vulnerabilities detected by sonarqube. 

## [#75 - Add SGW and LOYOLA building outlines + retrieve user location](https://github.com/benjaminsunliu/ConUMap/pull/75)
This was the first major PR of the project. It implemented a core feature of the app, displaying and moving a map that shows concordia buildings. Certain bugs such as some buildings not displaying correctly were found and fixed during review. Other refactoring opportunities were also addressed like moving a file its correct position in the file hierarchy, removing unused code, and extracting certain definitions to their correct location for easy reuse.

## [#87 - Unit Testing](https://github.com/benjaminsunliu/ConUMap/pull/87)
This PR was about the addition of all of our unit tests to date. We discussed potential problems with certain tests that would always pass no matter the condition of the code, or that would always pass since there were no assertions. It also was used to spread knowledge about the testing frameworks that we will be using throughout the project

## [#79 - Implement Toggle Between SGW and Loyola](https://github.com/benjaminsunliu/ConUMap/pull/79)
This PR looked at removing dead code, replacing values with references to have a single point of modification for app colours, and fixing a couple visual bugs with the help of several teammates.

# Release 2