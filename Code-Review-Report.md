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

## [#100 - Refactoring and Fixing SonarQube Issues](https://github.com/benjaminsunliu/ConUMap/pull/100)
This is the first main PR we have taken in terms of refactoring. We discussed mainly discussed small changes that would improve the overall quality of our code but also there were talks about understanding the code and why things were done a certain way. Opening discussions such as these on a variety of aspects of our code helped us make better QoL decisions for our codebase. However, it also made us realize that refactoring shouldn't simply be done with a single PR from time to time but rather constantly in all of our PRs. Essentially, when a refactoring issues is encountered, depending ont its severeness, it could be dealt within the same PR or in another small one.

## [#124 - Implement Directions with Google Routes API](https://github.com/benjaminsunliu/ConUMap/pull/124)
The goal of this PR was to show directions to the user by using the Google API. We shared about potential improvements for the API behaviour, making sure that UI stay consistent across merges and purpose statements of functions in order to increase readability and auto-complete. 

## [#121 - Shuttle Bus Schedule Integration](https://github.com/benjaminsunliu/ConUMap/pull/121)
This PR was meant for implementing the shuttle schedule data in order to be used as a viable transportation method later on. The discussions included moving the schedule to be dynamically fetched instead of statically and addressing messy logs in our tests that make our CLI test report not concise.

## [#101 - Display Transportation Options Except Shuttle](https://github.com/benjaminsunliu/ConUMap/pull/101)
The main goal of this PR was to show the different transportation options on the UI. We discussed changes that needed to be made in order to improving overall code health by refactoring code for better readability, less complexing, and higher cohesion. 

## [#137 - Allow Setting Building Start Through Pop Up](https://github.com/benjaminsunliu/ConUMap/pull/137)
The point of this PR was simple, allow the user to set the building they are viewing as a starting building for the directions they were going to search. We discussed a bug found where the start gets overwritten by the current location even after setting it. Furthermore, render optimization was discussed along some potential future refactoring tasks.
