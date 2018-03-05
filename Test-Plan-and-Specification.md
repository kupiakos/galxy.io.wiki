## Objectives
The purpose of creating this test plan is to ensure that our product runs smoothly and to help define tasks
and methods by which we will test our product that will help improve the quality of the game that we are designing. It will helps up detect most bugs in the program and also helps us keep in focus our end product that we are striving to produce. 

## Scope
We will divide our test cases into Server and Client side test cases specifically to test those two core parts of our project. 
Some test cases will cover both with shared server/client code.

## Functionality
As new and different features are added, the code will need to have comprehensive unit tests that throughly test the new feature. Before any new features or code is added, it must pass all the current unit tests to make sure it has not broken any other features. To avoid merge conflicts and to maintain code consistency, we will branch out different branches and only merge the code to the master branch having reviewed it with other team members.  In team code reviews, the function adding code should be reviewed as well as the unit tests, making sure they are present when needed and that they are properly tested. These features also need to be checked to make sure they follow the specified features and functionality of the requirements document.

## Risks
As the size of our project grows, the complexity will grow accordingly. Thus the effect of not testing properly will lead to a potentially broken app. As we build the project, we intend on minimizing the risk by planning tests during conception, implementing tests throughout development, and running the tests before merging code with the existing codebase as explained above. While conceptually creating and writing tests, we need to ensure that the tests accurately represent the state of the app. Many tests that pass, but don’t properly reflect the state are ineffective since they don’t give relevant information. Although numbers aren’t everything, we still need to make sure we have enough tests to verify we have proper coverage. In addition due to our small team, it is important that we are able to complete a viable product in the short time that we have and not be overwhelmed with too many tasks and features that won't be able to be completed or worse be completed very well. 
 
## Test Schedule
Unit & integration testing by individual developers will be automatic on features they are responsible for.
We will be essentially creating tests on the go testing the sections that we have coded according to our schedule as created previously.
Other manual tests will be performed weekly on the master branch and feature branches the developers are working on.

## Automated Tests
Unit and integration tests should be created as described in the Contribution Guidelines.
There should be a general goal of >80% code coverage.
Automated tests will be run automatically upon each branch merge, as well as manually.
This will be done with TravisCI running jest for unit tests and <a href="https://palantir.github.io/tslint/rules/ ">tslint</a> to validate code formatting quality.

Backend tests will validate the API in a black-box fashion, as well as unit tests returning expected values with a mock.
Automated frontend tests will validate the internal drawing functions with a mock, as well as other miscellaneous libraries.
Many of these functions will be shared between backend and frontend.

## Performance Tests
It is expected that the server should be able to handle at least 50 clients in a room, and at least 10 rooms.
The server should not fall behind in reporting anything, and a budget machine from 2014 should not have difficulty playing the game at 30 fps.

Every major frontend release will do a frontend stress-test.
Every major backend release will do a backend stress-test.

## User Acceptance Testing
The goal of user acceptance testing is to have actual software users test the software to make sure it can handle required tasks for our game. The testing will be done by all team members to make sure that it is expectable to play. Other user participants may be recruited. This testing will be accomplished through surveys of overall experience, quality and implementation of the game and the user experience as a whole.  The participants will use github issues to file bugs and undesired features or functionality. Participants will also talk to the team about the easiness of navigating through the product.

## Specific Tests
Testing physics of objects including:
* Correct movement and interaction/collision between objects and the edge of the map
* Correct behavior of size of objects overtime as they grow
* Correct behavior of death of object
* Correct behavior under high stress on the server
* Correct storing of user score and name
* Correct physics formulas
Testing User Experience:
* Ease of logging and in and playing
* Ease of understanding how to play the game and getting started