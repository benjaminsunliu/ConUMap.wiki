# Unit Testing

We will provide the description of unit testing activities and the testing report on a sprint-by-sprint basis to maintain a timeline of how testing has evolved over the course of development.

## Sprints 1 & 2

Unit testing was conducted using Jest. The tests cover the main interactive components of the app:

- **MapViewer** - renders the map, markers, clusters and polygons and also handles interactions like pressing and dragging the map.
- **LocationModal** - displayed when the location settings are not enabled
- **LocationButton** - allows the user to center or request location
- **CampusToggle** - switches between the SGW and Loyola campuses
- **BuildingInfoPopup** - displays information on the selected building

The renderCluster function could not be unit-tested directly because it is defined within the MapViewer component and is not exported. The behaviour was verified manually and indirectly by testing the MapViewer component.

The total number of tests is shown below.

<img width="289" height="77" alt="Screenshot 2026-02-09 at 2 37 24 PM" src="https://github.com/user-attachments/assets/ace8620a-06ce-498c-8650-355e6b9267f4" />

## Sprint 3

We continued using Jest with Typescript for our unit testing. Testing was expanded to cover the components:

- **BuildingSelection** - Allows the user to enter a start and end location for navigation
- **HighlightUserBuilding** - Testing the specific functionality that highlight the building the user is currently in
- **GetBuildingPolygons** - Tests a utility functions that queries our data to get the outlines of buildings

The total number of tests is shown below:

<img src="./assets/testing/sprint3-total-tests.png" height="77"/>

## Sprint 4

The unit tests we added matched the components used in the newly-implemented features this sprint. They were:

- **building-info-popup.tsx** - Popup showing building, info. Functionalities to set building as start and destination were added and tested
- **building-selection.tsx** - Building selection for navigation were added and tested
- **routes-info-popup.tsx** - Navigation popup for directions of different modes was added and tested
- **decodePolyline.ts** - Polyline decoding was added to display the line on the map
- **directions.ts** - Use Google Routes API V2 to get directions
- **map-viewer.tsx** - Many functionalities relating to map start and destination markers, mode change nodes and polyline were added and tested

The total number of tests is shown below:

<img width="268" height="87" alt="image" src="https://github.com/user-attachments/assets/51e80222-6cc7-49a0-af6b-55d83d4bab62" />

## Sprint 5

Continuing with our standard testing philosophy, we added tests _for every single feature_ added this sprint to achieve our coverage goals and high acceptance criteria for a feature to be considered as **complete**.

The components that were tested were:

- **Indoor navigation viwer** - Our main component for viewing floors and navigating inside concordia buildings.
- **Shuttle integraton with our current map viewer** - Thouroughly tested integration of the live shuttle data integration with the rest of our application.
- **Concordia API Connection** - The connection to the Concordia API for getting classes for a particular student using their Concordia Credentials.
- **Calendar view** - The main view for displaying all classes a particular is currently taking as well as the integration with navigating to the next class.

![sprint 5 total tests](./assets/testing/sprint5-total-tests.png)

## Sprint 6

We continued this sprint by testing the remaining features. Every single feature and test was autotmated.

The key components were:

- **Fastest path algorithm for indoor data** - The fundamental path navigation feature for indoor maps
- **Floor & Room selection** - viewing and selecting floors for users who want to see a specific rooom
- **Hybrid indoor and outdoor navigation** - Key component that needed integration testing with all of our previous features
- **Outdoor & Indoor POI** - all the points of interests that needed to be shown the users both inside and outside a building.

![sprint 6 total tests](./assets/testing/sprint-6-total-tests.png)

# Test Code Coverage

As above, the code coverage report is delivered sprint-by-sprint.

## Sprint 1 & 2

**Line coverage:**

<img width="896" height="332" alt="Screenshot 2026-02-09 at 2 41 10 PM" src="https://github.com/user-attachments/assets/4c78b28f-650d-4504-84c7-cc5648f2de4a" />

**Branch coverage:**

<img width="595" height="109" alt="Screenshot 2026-02-09 at 2 58 51 PM" src="https://github.com/user-attachments/assets/48a091cf-19e8-46b1-a82d-b08e3a36d861" />

**Function coverage:**

<img width="263" height="103" alt="Screenshot 2026-02-09 at 2 53 21 PM" src="https://github.com/user-attachments/assets/874e1bd3-ccd3-47dd-9342-2c68e6d68f5c" />

## Sprint 3

Coverage Report:

<img src="./assets/testing/sprint3-coverage-report.png" />

## Sprint 4

Coverage Report:

<img width="1018" height="577" alt="image" src="https://github.com/user-attachments/assets/ea3cfbc5-2423-4150-9b70-9d1505cd21e6" />

<img width="798" height="111" alt="image" src="https://github.com/user-attachments/assets/5a1c8a57-d9d8-4300-bc57-957e3d9bc18b" />

<img width="704" height="230" alt="image" src="https://github.com/user-attachments/assets/ac8ac0c5-8407-468d-b7c8-f80d30ef5750" />

- Statement Coverage: 94.38%
- Branch Coverage: 83.8%
- Function Coverage: 94.73%
- Line Coverage: 94.6%
- Total Number of Unit Tests: 173

Uncovered areas: mostly UI edge cases, map/platform-specific behavior, and external integrations

## Sprint 5

#### Line, Branch & Function coverage

![total coverage numbers](./assets/testing/sprint5-coverage-numbers.png)

#### All files coverage

![all file coverage](./assets/testing/sprint5-coverage-report.png)

## Sprint 6

#### Line, Branch & Function coverage

![total coverage numbers](./assets/testing/sprint6-coverage-numbers.png)

#### All files coverage

![Line coverage](./assets/testing/sprint6-line-coverage.png)

<img width="885" height="118" alt="image" src="https://github.com/user-attachments/assets/a588dbc6-71da-4190-8e81-e89ad2593a14" />

<img width="1750" height="545" alt="image" src="https://github.com/user-attachments/assets/67540f9a-9867-414f-8b91-050b131e9cfc" />

- Statement Coverage: 92.72%
- Branch Coverage: 84.72%
- Function Coverage: 93.66%
- Line Coverage: 93.12%
- Total Number of Unit Tests: 410


Uncovered areas: mostly UI edge cases, map/platform-specific behavior, and external integrations


# Acceptance Testing

Acceptance testing is used to verify that implemented features meet the requirements defined by the Product Owner.

For each feature, an acceptance test issue is created and labelled as an acceptance test. Each issue clearly describes the user acceptance flow and acceptance criteria that must be satisfied for the feature to be considered complete.

### Release 1 Acceptance Tests

The list of acceptance tests signed off by the product owner for Release 1 can be accessed through the following GitHub filter:

https://github.com/benjaminsunliu/ConUMap/issues?q=label%3A%22acceptance%20test%22+is%3Aclosed+milestone%3A%22Release%201%22

This link shows all issues that:

- are labelled acceptance test

- are closed

- belong to the Release 1 milestone

### Release 2 Acceptance Tests

The list of acceptance tests signed off by the product owner for Release 2 can be accessed through the following GitHub filter:

https://github.com/benjaminsunliu/ConUMap/issues?q=label%3A%22acceptance%20test%22+is%3Aclosed+milestone%3A%22Release%202%22

This link shows all issues that:

- are labelled acceptance test

- are closed

- belong to the Release 2 milestone

### Release 3 Acceptance Tests

The list of acceptance tests signed off by the product owner for Release 3 can be accessed through the following GitHub filter:

https://github.com/benjaminsunliu/ConUMap/issues?q=label%3A%22acceptance%20test%22+is%3Aclosed+milestone%3A%22Release%203%22

This link shows all issues that:

- are labelled acceptance test

- are closed

- belong to the Release 3 milestone

# End-2-End Tests

End-to-end testing was conducted using Maestro. The user acceptance flow and acceptance criteria are defined in the corresponding Acceptance Test issues. The recordings below show the execution of our end-to-end tests.

## Running Maestro Tests / Automation Research

We have explored the following methods for running maestro tests:

- Run Maestro locally on a developer machine:

  > This is the simplest way of running the maestro tests. A developer runs the React Native app on an emulator or simulator and executes Maestro flows with the CLI. It is useful for initial experimentation, debugging and acceptable for our current requirements of just uploading videos of the tests, but it is not automated at the team level yet.

- Run Maestro CLI inside GitHub Actions
  > This is a more realistic next step if we want CI automation without adopting cloud infrastructure right away. In this setup, GitHub Actions would build the app, boot an emulator or simulator, then run maestro test as part of the pipeline and upload artifacts. This keeps everything inside our existing CI, but it also means that we have to manage device setup and the extra complexity that comes with mobile runners. Currently we have not found an acceptable way to do this.

[Maestro Workflows](https://github.com/mobile-dev-inc/Maestro/tree/main/.github/workflows)

[Maestro CLI](https://docs.maestro.dev/maestro-cli)

- Use GitHub Actions to trigger Maestro Cloud
  > A simpler option to automate our maestro tests would be to use Maestro Cloud. The workflow would still build the React Native app in GitHub Actions, but instead of running tests on self-managed emulators, it would upload the app and flows to Maestro Cloud for execution. The problem with this is that it seems to be paid. However, there is a free trial option that we can try just to show the automation.

[Maestro Cloud](https://maestro.dev/cloud)
![alt text](./assets/testing/maestroCloud.png)

## Automated Maestro E2E Workflow
In our current setup, the end-to-end workflow begins when code is pushed to the repository, which triggers the GitHub Actions pipeline. The workflow builds the React Native application, boots an iOS simulator, installs the application, and executes the Maestro test suite automatically. During execution, a screen recording and detailed test reports are generated and uploaded as artifacts for review. This ensures that the user acceptance flow is validated consistently and that evidence of test execution is available for demonstration and debugging purposes. This automated pipeline reflects the intended continuous integration process for validating critical user flows and has actually shown to be helpful in catching bugs. 

![alt text](./assets/testing/e2eFlow.png)
![alt text](./assets/testing/htmlReport.png)


The workflow is ran on push to master and when a PR is opened. This helps reduce the usage while still catching issues early. 

During one pull request, the workflow failed upon opening, which revealed a hidden issue that had been introduced. This issue would likely have been much harder to detect through manual testing alone:
https://github.com/benjaminsunliu/ConUMap/pull/191#pullrequestreview-4026328206

The main limitations of this workflow are that it runs only on iOS and requires a relatively long execution time (approximately 30 minutes per run). An android version of the workflow was tested and did work, but was not kept because it would've used been too expensive to keep.

![alt text](./assets/testing/actions.png)


# Epic 1

## US1.01 Support both SGW and Loyola campus maps

[AT1.01.01](https://github.com/benjaminsunliu/ConUMap/issues/82)

https://github.com/user-attachments/assets/61062c39-e83c-4c4c-bf25-a2da05ce6d36

## US1.02 Distinguish campus buildings from city buildings

[AT1.02.01](https://github.com/benjaminsunliu/ConUMap/issues/83)

https://github.com/user-attachments/assets/872a1968-f722-478a-9ae3-5ee79ad98946

## US1.03 Show my current building

[AT1.03.01](https://github.com/benjaminsunliu/ConUMap/issues/84)

https://github.com/user-attachments/assets/bf9c8f00-1019-44bf-9e1a-bc4da8ae42f8

## US1.04 Show pop-up additional building information

[AT1.04.01](https://github.com/benjaminsunliu/ConUMap/issues/85)

https://github.com/user-attachments/assets/1c142e8c-de9e-4945-99d1-8032fae4060e

# Epic 2

## US2.01 Select start and destination buildings

[AT2.01.01](https://github.com/benjaminsunliu/ConUMap/issues/91)

https://github.com/user-attachments/assets/806ae503-dc04-4117-85d8-a342c71e87f8

## US2.02 Use current building as start

[AT2.02.01](https://github.com/benjaminsunliu/ConUMap/issues/93)

https://github.com/user-attachments/assets/6664868b-bf72-45e8-b79a-feaf489c135a

## US2.03 : Support SGW ↔ Loyola directions using Google API

[AT2.03.01](https://github.com/benjaminsunliu/ConUMap/issues/92)

https://github.com/user-attachments/assets/d963a4df-6f24-4535-9a68-3b6922ee7a4b

https://github.com/user-attachments/assets/dba70e8d-3631-4e4a-871d-6b0c984dae07

## US2.04 Support multiple transportation modes

[AT2.04.01](https://github.com/benjaminsunliu/ConUMap/issues/94)

https://github.com/user-attachments/assets/24bba704-be8d-4b3a-b99f-427b57d6fc55

## US2.05: Support Concordia Shuttle Service

[AT2.05.01](https://github.com/benjaminsunliu/ConUMap/issues/95)

https://github.com/user-attachments/assets/d1b04465-8381-48b9-b21f-63d0f8740564

# Epic 3

## US3.01 : Connect to Concordia API

[AT3.01.01](https://github.com/benjaminsunliu/ConUMap/issues/106)

https://github.com/user-attachments/assets/410a3f24-a014-4e3a-a909-8e411bc62da7

## US3.02 : Find the schedules of my courses and their classrooms

[AT3.02.01](https://github.com/benjaminsunliu/ConUMap/issues/110)

https://github.com/user-attachments/assets/12165cb2-0b61-4f9e-9366-40003b06ee8a

## US3.03 : Generate directions to my next class (based on the current time)

[AT3.03.01](https://github.com/benjaminsunliu/ConUMap/issues/114)

https://github.com/user-attachments/assets/e9b2000b-c605-4367-80a9-c81abc25b913

# Epic 4

## US4.01 : User can locate rooms on a specific floor)

[AT4.01.01](https://github.com/benjaminsunliu/ConUMap/issues/140)

https://github.com/user-attachments/assets/4f9b950e-c26f-4cbf-bfa5-36c1184c2980

## US4.02 : Show shortest indoor path

[AT4.02.01](https://github.com/benjaminsunliu/ConUMap/issues/145)

https://github.com/user-attachments/assets/5ca70def-5333-4a2f-b1c5-80641c4d46fb

## US4.03 : Show directions for students with disabilities

[AT4.03.01](https://github.com/benjaminsunliu/ConUMap/issues/148)

https://github.com/user-attachments/assets/b0feb0bf-4206-4ec6-89a7-c3f333fe0f97

## US4.04 : Highlight indoor points of interest

[AT4.04.01](https://github.com/benjaminsunliu/ConUMap/issues/158)


https://github.com/user-attachments/assets/d9558d0e-4d84-4db2-a63c-c2a71a87ed2f



## US4.05 : Be able to show directions between rooms in different floors

[AT4.05.01](https://github.com/benjaminsunliu/ConUMap/issues/155)

https://github.com/user-attachments/assets/3e5459e0-6947-4e0b-84e8-d7346ecd0f54

## US4.06 : User can view directions between rooms in different buildings and campuses

[AT4.06.01](https://github.com/benjaminsunliu/ConUMap/issues/151)

https://github.com/user-attachments/assets/5423d476-02b1-4466-a3f1-81e8dcb6cebf

# Epic 5

## US5.01 : Show the outdoor points of interest within range

[AT5.01.01](https://github.com/benjaminsunliu/ConUMap/issues/187)

https://github.com/user-attachments/assets/91bb3da7-9a08-4dbf-9402-cf7717ca1cd5

## US5.02 : Show directions to a selected outdoor point of interest

[AT5.02.01](https://github.com/benjaminsunliu/ConUMap/issues/185)

https://github.com/user-attachments/assets/06657804-087d-4684-b117-8c5df3a926fa

# Usability Testing

The three main types of usability testing under consideration are moderated, semi-moderated, and non-moderated. According to research, it has been shown that moderated usability testing, meaning usability testing conducted with a user in the presence of a moderator who notes down comments, pain points, and any other user interaction that is noticed, is generally regarded as the best way to determine if a product will be successful with future users. According to people in the industry, moderated usability testing is one of the strongest tools a UX Designer can have [1]. Unlike non-moderated testing, UX Designers can go deep into user research and get a glimpse of their thinking throughout each task. Non-moderated testing does have the advantage of being more scalable and easier to perform, but it doesn’t offer as many insights and makes it harder to adapt one’s product to the intended population [1]. Therefore, we think it is logical for us to plan for a moderated testing setting and find ways to do so.

During our last PO meeting, our Product Owner encouraged us to look into Online Usability Testing and explore the option. Hence, we have found multiple online tools that support online Usability Testing. Below are the best tools we have discovered (ranked best by popularity and positive reviews). Each will be briefly introduced, have its pros and cons presented, and lastly, an overall conclusion on the tool to be used will be made.

[1] ]B. Krawczyk, “Moderated usability testing: All you need to know - LogRocket Blog,” LogRocket Blog, Aug. 05, 2024. https://blog.logrocket.com/ux-design/moderated-usability-testing/

- **Lyssna**
  <br><img width="702" height="306" alt="image" src="https://github.com/user-attachments/assets/932a3300-959e-4dd8-8850-8971bf1275db" /><br>
  Lyssna is a popular usability testing tool used by startups. It supports moderated online usability testing. Besides Testing, it has a Recruitment feature, where testers are found and recruited on the site.
  <br><img width="324" height="131" alt="image" src="https://github.com/user-attachments/assets/f3a0c020-297d-46d1-81eb-35ba437d1c52" /><br>
  <img width="336" height="296" alt="image" src="https://github.com/user-attachments/assets/5d0b108f-b21e-4018-84f1-4a8ff2163c9f" /><br>

- **Maze**
  <br><img width="80" height="34" alt="image" src="https://github.com/user-attachments/assets/3d1ae9d7-32b9-49cb-b0e4-f55c638f070e" /><br>
  <img width="592" height="465" alt="image" src="https://github.com/user-attachments/assets/3b72280e-a3fd-4601-95d3-2f0aafcc69ac" /><br>
  Maze is another Research and Usability Platform, which, unlike Lyssna, provides services up-to-date with current technologies— namely with its Maze AI service. Similar to the previous platform, a free tier is indeed offered, yet it is even more restricted and doesn’t allow moderated usability testing (the latter is only available for Enterprise plans). One of its best marketed points is that it’s a rapid testing platform which supports various UI&UX tools such as Figma, Adobe, etc and provides Maze Experiments, survey-styled follow-ups created with the platform’s Maze AI.<br>

<img width="319" height="146" alt="image" src="https://github.com/user-attachments/assets/2d466132-13cb-4ad9-8a65-e2bdaca6da89" /><br>
<img width="328" height="194" alt="image" src="https://github.com/user-attachments/assets/92c66a0a-be64-407b-a8a9-a2f5e8d4a134" /><br>

- **UseBerry**
  <br><img width="540" height="307" alt="image" src="https://github.com/user-attachments/assets/efc75753-14de-483d-b96a-2ef37632bed8" /><br>
  UseBerry is a platform similar to Lyssna. A main difference it has is that it offers mostly unmoderated testing. Besides testing, the platform offers Five-Second-Tests, tests that last five seconds in order to better assess the tested product's visual clarity and the user’s intuition in using it.<br>
  <img width="320" height="98" alt="image" src="https://github.com/user-attachments/assets/f1fbaa65-333f-48a0-9e7a-9d410a93206c" /><br>
  <img width="325" height="114" alt="image" src="https://github.com/user-attachments/assets/e753a496-38f8-4d91-93a1-5623e643b093" /><br>

Conclusion:
Due to the nature of our product, that is, it being a campus navigation app, purely relying on a Figma clickable prototype for usability testing will not be truly representative of the experience and frustrations our users might experience while using ConUMaps.

Interestingly, companies like Apple have conducted active moderated usability testing with an early version of their Maps app, having a small set of testers test pre-planned paths on the app [2]. Due to its similarity to our app, that is, both utilize map navigation, it would be best to adopt a similar approach as opposed to testing static map frames created on Figma. Instead of playing pretend with a clickable prototype, it would greatly benefit our team to have users test our app at its earliest stage with ExpoGo, since this would help us track app crashes, bugs, and monitor the users’ navigation tasks and feedback before sending our product to production.

We will be performing Usability Tests in two waves: Exploratory Usability Testing and Full Usability Testing. In both, the moderator will start an instance and have the tester download the ExpoGo app and scan a QR code to begin testing.

[2] “Achieving Greater Accuracy for Map Software with In-market Raters,” Appen.com, 2020. https://www.appen.com/case-studies/greater-map-software-accuracy

**--> We will conduct two waves of active guerilla-type semi-moderated and moderated testing respectively**

## Planning

We have the privilege to have access to @Hack CTF’s participant base of 1008 students from various universities across all provinces. Testing with such a user base is really interesting since the competition participants are required to navigate from one campus building to another, and some, not knowing how to navigate, could greatly benefit by using ConUMaps, actually testing it in real time to reach a goal. Missing out on such an opportunity would be disappointing. This is why we plan on having two separate sets of usability tests.<br><img width="625" height="347" alt="image" src="https://github.com/user-attachments/assets/3255c969-9594-40b1-8966-29fdc1df4a9d" /> <br><br>

<img width="662" height="64" alt="image" src="https://github.com/user-attachments/assets/014281f7-5276-4e6c-b353-ddf73746484a" /><br>
The following will be a semi-moderated usability test conducted during the @Hack CTF competition. Users will be encouraged to download ExpoGo, scan the QR code, and explore the app. They will be prompted for feedback on the layout and design, and will be encouraged to use it during the event. Each user will have to fill out a survey about their experience and will be given an email to reach out to if they notice any bugs.
This preliminary usability testing will help us gather insight and help us improve and prepare our app for the full, thorough usability testing (2nd Wave).

\*By filling out the survey, the testers will also inform us of their intent to participate in our second set of usability tests. This will help us recruit future testers and potential users. It is important to note that this first set of tests will target a larger audience, as opposed to the last set of usability tests, which would select a few participants.

### User Group Characteristics- 1st Wave of testing

Students from Canadian universities (Concordia, UofT, etc) of different genders and ages (19-25). The latter are @Hack CTF attendees, based on past statistics, 80% of participants are Concordia University students. Nevertheless, we expect not all participants to be familiar with Concordia's campus as detailed in the Research section above.

<img width="458" height="49" alt="image" src="https://github.com/user-attachments/assets/0280620b-9684-46c5-a64b-c4eaa92cf10c" />

This one is the rigorous part of our Usability Testing endeavors. Selected users from the first wave of tests will be scheduled for moderated tests in which they will be tasked with specific tasks to perform. The moderator will be taking note of how well the user performs the tasks independently as well as any remarks and observations. Multiple metrics will be analyzed such as heatmaps, error-rates, etc. It will be equally possible, to use the Maze platform in parallel to the tools used for the Second Wave due to project requirements-- this will also help us go into depth with our analysis and gain more insights on static UI designs as users may be focused with functionalities and tasks during the active guerilla tests we plan to conduct.

Later, all data will be mapped into Miro and analyzed for analytics.
Some tasks the users will be prompted to perform will be as follows:<br>

- Switch from the Loyola campus to the SGW campus
- Find the Hall Building
- View the Hall Building opening hours
- Get directions to the Hall building
- Select the walking navigation option
- Select the Concordia Shuttle navigation option
- Select the Accessibility Navigation parameter
- Start the navigation

- Open the Class Schedule in the app
- View the directions to your next class

- Search for the following classroom: MB 3.210
- View navigation routes
- Select the Bus navigation option
- Start the classroom navigation
  \*at this stage, the moderator will follow the user and observe how they use the app to navigate indoors and outdoors

### User Group Characteristics- 2nd Wave of testing

During the first wave of testing, participants filled out a survey where they indicated whether they were a Concordia student and if they wished to partake in further tests.
For this stage of testing, a small sample of Concordia students (survey responders) will be selected. In-person meetings will later be scheduled for monitored usability testing.

## Metrics

_List the metrics that you will use along with a description/definition._

For the first wave of testing we will be collecting qualitative data about our application via a google forms survey.

For the second wave of testing (which will be moderated) we will collect the following metrics:

- Measure the time it takes for a user to find directions
- Measure the amount of misclicks and lags that happen while the user is navigating-> from Maze Recordings
- Overall user satisfaction at each stage of the task at hand
- Overall task success rate
- Heatmaps
- User’s ability to perform tasks autonomously (track the number of times they ask questions or require assistance– note down the question as well)

**Overall, for both waves of active moderated guerilla Usability Testing conducted, the following tools will be used: Miro (moderator will note down observations), ExpoGo (to test the app), Google Forms (feedback and recruitment) \*testing will happen in person**

## Test results- First Wave of Usability Testing (Conducted on March 7th)

Google Forms questions can be accessed here: https://docs.google.com/forms/d/1PR-ibX5Zxbr6jFmCiALPqGBr55MC-1-no5BHwbL7RQc/edit <br>
Participants have been approached during @Hack's career fair. In total, 14 responses have been collected which is a good sample size for the First Wave of Usability. Below are the graphs and statistics obtained from a quick dry-run of the navigation functionalities:<br>
<img width="587" height="233" alt="image" src="https://github.com/user-attachments/assets/e6128b99-290d-44a3-8231-72c9483518e0" /><br>
<img width="596" height="226" alt="image" src="https://github.com/user-attachments/assets/147241d2-de62-4f99-906f-b62441871d9d" /><br>
<img width="592" height="223" alt="image" src="https://github.com/user-attachments/assets/325a2697-5118-41ee-9f4c-1650269259d1" /><br>
<img width="597" height="393" alt="image" src="https://github.com/user-attachments/assets/d9dc4349-b8dc-4e7c-aee1-02795b959f24" /><br>
<img width="595" height="396" alt="image" src="https://github.com/user-attachments/assets/c6e4e2a1-3be1-427a-9e39-706412fcea13" /><br>
<img width="605" height="281" alt="image" src="https://github.com/user-attachments/assets/384045f7-2d4a-4997-b67f-298f17548bb1" /><br>
<img width="592" height="261" alt="image" src="https://github.com/user-attachments/assets/f025c1d8-73c1-4c25-8020-6c99701ea541" /> <br>
<img width="585" height="222" alt="image" src="https://github.com/user-attachments/assets/ccef380b-e6c9-48e2-856c-cd392347d6a6" /><br>
<img width="595" height="226" alt="image" src="https://github.com/user-attachments/assets/d3ec4c2b-e2fd-4d4c-85cf-1c8b229875f7" /><br>
<img width="588" height="226" alt="image" src="https://github.com/user-attachments/assets/93101404-68f9-4c8f-ae43-7a049bbad09e" /><br>
<img width="598" height="318" alt="image" src="https://github.com/user-attachments/assets/2f0d4ae1-fcff-463c-bc18-bd1de4363bfd" /><br>

## Analysis and actions- First Wave of Usability Testing

As discussed above, 14 people have participated in the First Wave of Usability testing. This is a good sample size since not all participants will be contacted; indeed the survey is a Convenience-style survey where users can inform us of their interest to get involved in the second wave. More importantly, out of all participants from the First Wave, only Concordia Students who agree to be contacted will be brought in for the Second Wave of Tests. Later, in person meetings will be arranged to conduct the Second Wave with each selected participant. <br>
What we can infer from the survey results: <br>
A good portion of the responders (42.9%) were Concordia students familiar with the campus, the other 57.9% were outsiders unfamiliar with the campus. Indeed, conducting a provisionary First Wave of testing during a Hackathon proved to be a great idea since we received unbiased participants who can truly assess if our app is clear and makes the campus easier to navigate.<br>
The search feature being the first thing the user sees on the home screen once they open the app, makes it obvious as to why 57.1% of users tried interacting with it first. We can infer that the refactoring of Feature 2 has proven itself successful since our goal was to prompt the user to search for a building/class to later receive navigation options.<br>
Many responders found our app easy to use and intuitive (low ambiguity, high affordance). As a matter of fact, 85.7% of participants understood how to navigate the map right away. On a scale of 1 to 5 where 5 is the highest, 7 responders ranked our app a 4/5 for usability and 6 responders gave it a 5/5. Only one responder ranked it with a usability score of 3.<br>
When it comes to improvements, the users would like to see navigations through the tunnel (some of Concordia's buildings are accessible underground, and it is quite a popular route for many students during the winter months). Such improvements could be addressed in later sprints.<br>
Overall, 78.6% stated that they are highly likely to use ConUMaps to navigate on campus. A mere 14.3% disagreed and 7.1% were undecided. Based on such statistics, we can consider our app successful and desirable amongst the users.<br>

Lastly, 6 participants agreed to be part of the second wave of testing. Having recorded their personal emails, we will reach out to each one of them to book in person appointments for the most rigorous round of Usability Testing, the Second Wave.

## Second Wave of Usability Testing (Issues and Solutions identified)

https://docs.google.com/document/d/1vK3lP-W4dGi659AWoX4kTGoRxSnlMk_XsBdcSyc9utU/edit?tab=t.iic0m1129ujz

Following on the comments and recommendations given during the 3rd Deliverable, we have conducted a total of 4 different Usability Tests on top of testing done during Phase 1 and have collected Quantitative and Qualitative data. To add, in order to deliver more data for our last Deliverable, we have recruited a total of 25 participants for Usability Testing (Phase 2)

**Overview of Issues identified for each Usability Test Conducted, followed by the Solutions:**
\*more details about each test can be found below

**Issues identified during the Preference Usability Test (floor layout design):**

1. Users preferred the detailed design, yet some wished to receive a larger font for the classrooms because they found the current one too small to read (written comments that were reported).
2. Few misclicks occurred, however to further from the heat maps we noticed that some users tried interacting with the Instructions pop-up.

**Solutions to the issues of the Preference Usability Test:**

1. Increase the font size for accessibility. [Change Link](https://github.com/benjaminsunliu/ConUMap/pull/198/changes#diff-867a2a88b6705438b975de0e72e64abda7213e29280fe8ef8b3df894ea879f9a)
2. The container which included the current step instructions was blended with the background and its highlighted border was removed in order to decintivise the user from thinking its a clickable button and to prevent unwanted interactions from the user and increase efficiency [Change link](https://github.com/benjaminsunliu/ConUMap/pull/200/changes#diff-f4bef104893bff50831a2f4072735ade291a96c084f15196ad4f2735e5540237R120-R126) | [Image link](https://github.com/benjaminsunliu/ConUMap/pull/200#issue-4191810431)

**Issues recorded during A/B Testing (feature to view indoor floor plans: multiple buttons for each floor VS slider floor selector):**

1. The “Buttons design” (Design#1) had multiple UX issues, but due to it being the least efficient design (read the results section to see why), we will not be tackling its issues
2. The slider design was harder to manipulate than we thought initially. It was extremely sensitive, and some users– even though the slider design performed best– wanted to see changes

**Solutions:**

1. Not Applicable since we went with the efficient design instead (Design#2)
2. Some users noted in comments that they liked the slider but wished to have a 3rd option to better select the floors-- a user reported that they had a hand injury and that the buttons design was horrific for them and that the slider was a better, yet they suggested buttons or a dropdown to navigate floors within the slider. For simplicity, we refactored the chosen design to contain buttons: Previous and Next Floor to ease floor navigation. This solution was implemented as part of the integration of indoor floor selection therefore the link shows the improvement as part of multiple other files. [File link](https://github.com/benjaminsunliu/ConUMap/pull/198/changes#diff-f4bef104893bff50831a2f4072735ade291a96c084f15196ad4f2735e5540237) & [PR summary link to look at the output UI](https://github.com/benjaminsunliu/ConUMap/pull/198#issue-4184006438)

**Issues found during the in-person guerrilla Usability Testing:**

1. The tests have gone smoothly; some users were even anticipating steps which showed how intuitive our design was. Users were filmed with permission such that we could rewatch the test to note down the time taken per task as well as notice discrepancies. Only one issue has been mentioned and recorded: outdoor POI markers were a bit too large and covered the building markers; users found it difficult to use.

**Solution:**

1. Make the POI outdoor markers a bit smaller and have building markers overlay on top of them

**Issues recorded during the Maze full-scale usability test:**
Since unrefactored designs shown previously have also been used, the comments above are equally applicable for this test. Hence, only new issues will be reported below as the previous ones have a set-out plan to be addressed.

1. Some users seemed to take a lot of time to locate the indoor POI selector
2. Users took longer to trigger the indoor search, some misclicked and were stuck in the floor viewer

**Solutions:**

1. Set important POIs as visible by default and let the user use the selector to further enhance their visibility. [Change Link](https://github.com/benjaminsunliu/ConUMap/pull/200/changes/3567953a8a347f09bbfad6fd07319aa82e44b146#diff-e0df713f004172275e2f3b857a487d097fcfe1acd8056c55cae63685096b3e8eR18-R20)
2. This issue links back to the A/B Test -> by adding a navigator view within the floor plan viewer, users should locate the feature faster and with ease

<img width="278" height="356" alt="image" src="https://github.com/user-attachments/assets/a09c44cb-6523-4faa-afb5-9022723f1764" />
<img width="279" height="220" alt="image" src="https://github.com/user-attachments/assets/6a804693-c92e-4c9b-8ebe-6a3844595dac" />
<br>

### Preference Usability Test (Floor Layout Test)

<img width="434" height="98" alt="image" src="https://github.com/user-attachments/assets/123e8989-dd94-46f7-8e55-90d483fccb31" />

Most participants were able to complete the usability test, with a 92.3% success rate. Only 2 individuals were not able to fully complete the tasks, hence why the drop-off rate is 7.7%. Due to our Preference Usability Test presented a design that did not perform well with the users, resulting in a 48.3% misclick rate. Watching over the user sessions, it can be noticed that most of these misclicks indeed came from Design#1. Naturally, interpreting such results leads us to implement the other design, which drastically overperformed Design#2.
<br>

<img width="650" height="70" alt="image" src="https://github.com/user-attachments/assets/9a97689f-84f8-49dd-afbf-4dfa839d0fda" />

Analyzing the results, we find that indeed, Design#1 had better user engagement, as we can see by the heatmaps showing that users selected the correct elements to interact with to complete their navigation task.
<br>

<img width="301" height="230" alt="image" src="https://github.com/user-attachments/assets/cbb4fa58-1954-46ca-81d9-ab6cb17a5050" />
<br>

By observing user session recordings, we can find multiple misclicks of the user tapping on the classroom layout to obtain the missing information, even though such parts were not interactive.
<img width="400" height="288" alt="image" src="https://github.com/user-attachments/assets/fc9b4377-f0f5-440d-946a-fac003d98cff" />
<br>

On average, it took users 66.7s to test both designs, meaning that for fairness, we can assume that each took on average 33.35s. A total usability score of 77 has been recorded due to the high misclick rate of the first design and the 7.7% drop-off.
<br>
<img width="467" height="243" alt="image" src="https://github.com/user-attachments/assets/908e0274-3d17-40a9-b6e7-3ff3cfe9bc17" />
<br>

Even though Design#1 was the most popular and desired one, it still had room for improvement. Following a PO Feedback session, the PO recommended that we remove the instructions component and keep it simple to a user navigation line only. According to user feedback, deleting such a component wouldn’t affect the users much since most participants commented on the layout and colours. The instructions panel did not receive much user traction, and if removed, shouldn’t cause a loss for our app’s UX.

A few user comments on Design#1
<br>
<img width="448" height="344" alt="image" src="https://github.com/user-attachments/assets/9be07284-f4e3-4371-8cf5-c0093f81c345" />

### A/B Usability Testing (Accessing a Building’s Floor Plans)

To better decide on the design to implement for the Building Floor Plan Access, we have conducted A/B usability testing to assign test users on two different design paths to determine which one performs the best.

For both designs, users had to use a “View Floor Plans” button. Interestingly, implementing a “View Floor Plans” button in the information pop-up of a building has proven to be a great choice of implementation since all users selected the element with no fault at a 0% misclick rate.

Heatmap illustrating the influx of users properly interacting with the View Floor Plans button
<img width="262" height="265" alt="image" src="https://github.com/user-attachments/assets/50e81135-6fb2-4443-99f4-73586a559d65" />
<br>
Comparing both results, the button layout and the slider layout, we noticed that the majority of users had a significantly more positive experience using the slider compared to the group who used the button layout to view all floor plans of a building.
<img width="589" height="156" alt="image" src="https://github.com/user-attachments/assets/2db2b0cb-e8e7-45d2-bccd-5b2d8820568c" />
<br>
Although it has a success rate of 100%, implying that all users were able to understand and complete the assigned navigation task, it is noticeable that this design has a very high misclick rate of 66%. Moreover, it has obtained a calculated usability score of 73 with an average time of 20.7s to complete the task.
<br>
<img width="585" height="301" alt="image" src="https://github.com/user-attachments/assets/3cd6d49f-4847-4166-8580-1eb28803cce2" />
<br>
<img width="448" height="85" alt="image" src="https://github.com/user-attachments/assets/94ccf45d-e7d1-4c69-add9-12cc7e7e40e6" />
<br>
On the other hand, when it comes to the second design, the Slider, it has been recorded that users had an easier experience interacting with it. Indeed, this design obtained a higher usability score compared to the first design, that is, a total usability score of 94, and a total average time of roughly 50% of the time recorded for the button design (10.8s compared to 20.7s) <br>
<img width="568" height="297" alt="image" src="https://github.com/user-attachments/assets/1be57d37-f42a-412e-9d55-789f928d63ab" />
<br>
Observing such results, we infer that the Slider design is the one to be implemented. However, the latter has room for improvement, namely its 11% misclick rate. To add, certain users enjoyed the slider, but wished to have a faster way of navigating. Upon further consideration, implementing a next and previous floor button would increase efficiency. Indeed, instead of sliding a bar to select a floor, users would next and previous button design that would reduce the scrolling a user would need to do to select a floor.
<br>

### Full-Scale Usability Testing with Maze (“exploration”)

During our First Phase of testing, we have encountered multiple issues with the platform: screen recording wouldn’t be enabled automatically for users testing on a mobile device and Maze doesn’t support app prototypes, meaning that with a website implementation, some users with smaller screens had a zoomed-out interface which increased misclicks and made navigation harder.
A solution: we encouraged users to download the Maze Participate app in order to have screen recordings enabled for mobile testers.

The following test was semi-moderated and allowed users to explore our app more to complete tasks. As a result, we obtained heatmaps to better assess which elements were the most interactive as well as the total average time taken to complete the full-scale usability path to compare the average time progression. The average time taken to complete the task was 96.1seconds and the overall usability score was 80.
<img width="448" height="294" alt="image" src="https://github.com/user-attachments/assets/6ec0c99b-73a8-473b-82d2-39458dbf5ac6" /><br>

### In-Person Guerrilla Testing

Following our Preference Usability Test, we implemented Design#1 with a slight correction advised by our PO. As a result, it has been recorded that users took on average 24.7seconds, a 135% decrease compared to the initial time taken by users during the first set of testing (33.35). With fewer components to observe and interact with, users took less time to complete the task, increasing the overall efficiency of ConUMaps.

In accordance with our A/B Testing results, we implemented the Slider Design with a slight twist of having a drop-down menu to select the floors. Initially, it took users 10.8s to complete the task; with the latest design refactoring, it took users 8.5s, a 79% decrease, which improves our app usability and user experience.

Guerilla Testing Data:
<img width="681" height="216" alt="image" src="https://github.com/user-attachments/assets/98c8e23b-39d6-4d54-bc3e-838e56c9a03d" />
<img width="564" height="310" alt="image" src="https://github.com/user-attachments/assets/70300c93-4bf7-4165-a504-6043e8e50ce3" />
<img width="421" height="251" alt="image" src="https://github.com/user-attachments/assets/89eaf186-1d49-44d5-a3f0-51e229a7736c" />
<img width="525" height="285" alt="image" src="https://github.com/user-attachments/assets/8ef9e945-59b1-4f49-accd-ac310b7e71c5" /> <br>
The “dry-run” usability testing refers to our Phase 1 Usability testing. As discussed during the last deliverable, we have divided our Usability Testing plan into two phases. During the first phase, some participants had the chance to experiment with our early design prototype on Expo Go. The recorded average time has been unfortunately approximated, ergo we know for a fact that more than two minutes were taken per user. To make a proper estimation as engineers, we have set the average time to 120seconds in order to better illustrate the weaknesses of our early prototype. We could have not included such a data point, yet we believe that adding it better illustrates our app’s progression. Indeed, such an estimation is a direct correlation from our Deliverable 3 Usability Test being restricted to qualitative data only.









# Performance Testing

Performance testing is used to evaluate the speed, responsiveness, and stability of the mobile application during user interactions such as building search, route generation, and navigation between campuses.

Tools Researched

- React Native Performance Monitor
- React Developer Tools
- Firebase Performance Monitoring

### Selected Tools

React Native Performance Monitor and React Developer Tools (Profiler)

These tools were selected because they provide real-time monitoring of UI performance and component rendering behaviour during user interactions.

### Metrics Evaluated

- Frame Rate (FPS)

  Measures the smoothness of UI updates by tracking how many frames are rendered per second. It displays the performance of both the JavaScript thread and the native UI thread.

- React Component Rendering Time

  Measured using the React DevTools Profiler to analyze how long components take to render during user interactions.

- Layout and Passive Effects Execution Time

  Evaluates the time spent executing layout effects and passive effects, which represent side effects triggered after the rendering process.

<img width="1077" height="544" alt="Screenshot 2026-03-08 at 8 02 34 PM" src="https://github.com/user-attachments/assets/236ac31e-fd6a-4e09-8204-348bb2c12412" />

Building Selection Interaction

- Render duration: 12.4ms
- Layout effects duration: 0.1ms
- Passive effects duration: 0.8ms

These results indicate efficient component rendering and responsive UI performance.
