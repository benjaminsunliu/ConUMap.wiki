# Unit Testing

## Sprint 1 & 2
Unit testing was conducted using Jest. The tests cover the main interactive components of the app:
* **MapViewer** - renders the map, markers, clusters and polygons and also handles interactions like pressing and dragging the map.
* **LocationModal** - displayed when the location settings are not enabled
* **LocationButton** - allows the user to center or request location
* **CampusToggle** - switches between the SGW and Loyola campuses
* **BuildingInfoPopup** - displays information on the selected building

The renderCluster function could not be unit-tested directly because it is defined within the MapViewer component and is not exported. The behaviour was verified manually and indirectly by testing the MapViewer component.

The total number of tests is shown below.

<img width="289" height="77" alt="Screenshot 2026-02-09 at 2 37 24 PM" src="https://github.com/user-attachments/assets/ace8620a-06ce-498c-8650-355e6b9267f4" />

## Sprint 3
We continued using jest with typescript for our unit testing:
* **BuildingSelection** - Allows the user to enter a start and end location for navigation
* **HighlightUserBuilding** - Testing the specific functionality that highlight the building the user is currently in
* **GetBuildingPolygons** - Tests a utility functions that queries our data to get the outlines of buildings

The total number of tests is shown below:

<img src="./assets/testing/sprint3-total-tests.png" height="77"/>

# Test Code Coverage

## Sprint 1 & 2

**Line coverage:**

<img width="1566" height="580" alt="Screenshot 2026-02-09 at 2 41 10 PM" src="https://github.com/user-attachments/assets/4c78b28f-650d-4504-84c7-cc5648f2de4a" />

**Branch coverage:**

<img width="595" height="109" alt="Screenshot 2026-02-09 at 2 58 51 PM" src="https://github.com/user-attachments/assets/48a091cf-19e8-46b1-a82d-b08e3a36d861" />

**Function coverage:**

<img width="263" height="103" alt="Screenshot 2026-02-09 at 2 53 21 PM" src="https://github.com/user-attachments/assets/874e1bd3-ccd3-47dd-9342-2c68e6d68f5c" />

## Sprint 3

Coverage Report:

<img src="./assets/testing/sprint3-coverage-report.png" />

# Acceptance Testing
**TO BE UPDATED**
*For each acceptance test you will make an issue and the issue will be labeled as “acceptance test”. The acceptance test will clearly describe the acceptance criteria. When you demo a feature to your product owner, you will go through the acceptance criteria step by step. If the product owner is satisfied with the feature, he/she can sign-off by adding a comment to the issue with his/her account. If the product owner is not satisfied with the feature, he/she should add comments explaining his/her concerns and suggesting changes.
For each release, you should provide a link with the acceptance tests signed-off or commented by the product owner for further improvements.
In GitHub you can simply add the following suffix to your project url
issues?q=label%3Aacceptance-test+is%3Aclosed+milestone%3A"Sprint+3"

where label indicates the label you use for acceptance tests (typically acceptance-test)
is indicates the status of the acceptance test (open or closed)
milestone indicates the Sprint (typically acceptance tests should be done in the last sprint of each release)*

# End-2-End Tests

End-to-end testing was conducted using Maestro. The user acceptance flow and acceptance criteria are defined in the corresponding Acceptance Test issues. The recordings below show the execution of our end-to-end tests.


## US1.01 Support both SGW and Loyola campus maps

[AT1.01.01](https://github.com/benjaminsunliu/ConUMap/issues/82)

https://github.com/user-attachments/assets/c41cc0ff-0793-4b75-a403-c034e27e7203


# Usability Testing
In this stage of our project, we are still investigating the ways we can conduct usability tests.
So far, research has shown that semi-moderated guerrilla-type tests would be best due to the nature of ConUMaps. Indeed, we plan on having students on campus test our prototype in real time and reflect on their experience. This should provide enough data to later analyze and improve our app to reflect user demand and accessibility.

## Metrics
*List the metrics that you will use along with a description/definition.*
- Measure the time it takes for a user to find directions
- Measure the amount of crashes and lags that happen while the user is navigating
- To be continued

## Tools
*Discuss the research you did on tools and justify the selection of the tool(s) you will use.*
Lyssna - TBA
Maze - TBA
Google Forms and Miro - TBA

## User group characteristics/Load characteristics
*For usability testing, present the characteristics (gender, age, technical expertise, etc.) of the test user group. If the test users are not the actual end-users, show that the characteristics of the test users are similar to those of the intended end-users.*

## Test results
*Depending on the tool(s) you selected, there are different kinds of generated reports (hot spots, mis-clicks, engagement time, time to complete a task, user errors).
In Release #3 you will add the reports after your UI improvements and compare with the previous ones.*

## Analysis and actions
*Analyze the reports and explain the actions you will take for UI improvements.
In Release #3, include pull requests implementing the actions for UI improvements.*