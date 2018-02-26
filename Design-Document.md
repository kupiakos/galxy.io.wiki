Overall, the system will be designed with Typescript, Express, and Socket.io.
Other details provided in the [Contribution Guidelines](https://github.com/kupiakos/galxy.io/wiki/Contribution-Guidelines).
Take the basic design of agar.io and modify it to be gravity-based for this game.

## Front-end Architecture
The application will be single page, with only one static HTML needing to be served.
All major user interaction and display will be through an HTML canvas, updated live by connecting to a WebSocket on the server, using Socket.io.
Any game events will be pushed from the client to the server, and vice versa.

## Back-end Architecture
Clients will be organized into rooms. In each of these rooms, clients will receive updates about new events from every other client.

Currently, the database can be stored all in-memory.
However, it still should be surrounded by an object to allow for movement to databases if needed.

![Client/Server High-Level](https://raw.githubusercontent.com/kupiakos/galxy.io/master/org/Client-Server-HighLevel.png)

## Gameplay

After picking a username, the player joins the game.
They will start controlling a smaller star, which can navigate and manipulate its orbit to control larger stars.
See the Product Requirements for additional information.

Preview:
![Sample with Grid](https://raw.githubusercontent.com/kupiakos/galxy.io/master/assets/images/Sample-Grid-CompleteCircle.png)