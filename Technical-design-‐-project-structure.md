# Project Structure
The project is written in Java, with elements of HTML/CSS/JS (used for the client part and the administration page on the server).

The project consists of four components:

* krana-board: Implements the logic of the Lorcana game. This part contains the "player's part of the table," including the deck of cards, cards in hand, element counters, and card behaviors. I aim to write this in "pure" Java—without dependencies on Spring Boot, databases, front-end frameworks, messaging systems, etc.
* krana-server: The technical/database/backend/WebSocket server part of this project, integrating "krana-board" with dependencies such as ORM, API, Kafka, etc. It is written using Spring Boot.
* krana-web-common: Contains common elements, data models, and utilities shared between krana-server and krana-client.
* krana-client: A client application written as a Spring Boot MVC application.

Since I am not familiar with Angular or React, I decided to write the first client as a Spring Boot MVC application.
The krana-server is designed to be "client-independent." You can create your own client using REST (for login, sign-up, and non-game-related elements) and WebSocket.

# Network Communication
Communication between the server and client occurs via WebSocket (https://en.wikipedia.org/wiki/WebSocket). I plan to use serializable objects (in JSON format), similar to REST but in real time.