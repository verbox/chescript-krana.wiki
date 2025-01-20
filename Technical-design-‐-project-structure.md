# Project structure
Project is written in Java, with elements of HTLM/CSS/JS (as client part and administration page in server). 

Project has four elements:
* krana-board - logic of Lorcana game. This part contains "player part of table", so: cards in deck, cards in hand, elements counter, behaviour of cards. I want to write it in "pure" Java - without dependency of Spring Boot, databases, frontend, messages, etc.
* krana-server - technical/database/backend/Websocket server part of this project, "krana-board" with dependencies, as ORM, API, Kafka etc. Written using Spring Boot.
* krana-web-common - common elements, data, models in krana-server and krana-client.
* krana-client - client as Spring Boot MVC application.

Cause I'm not similar in Angular/React - I decided to write first client as Spring Boot MVC application.

krana-server should be "client-independent", you can write your own client, using REST (for log in, sign in, elements which are not part of game) and Websocket.

# Network communication

Comunnication between server and client by WebSocket (https://en.wikipedia.org/wiki/WebSocket). I will use serializable objects (as JSON), similar like REST, but in real time.