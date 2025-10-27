In the context of a web application serialization plays an important role. All data received and sent from the client is serialized and on top of that serialization is also used in other areas. 
This page documents the process of different serialization approaches in the application.

All serialization used in the project is JSON based. Spring Boot uses [Jackson](https://www.javadoc.io/doc/com.fasterxml.jackson.core/jackson-databind/2.8.5/index.html) for this by default.

## REST API
The client is expected to send JSON objects to the server when sending data. These JSON objects are parsed with the Jackson ObjectMapper. For this purpose a custom ObjectMapper implementation was created.

## Database
Games can be saved to the database with their game state and result state in the jsonb format to allow for different objects for different games. The serialization happens through the subtype, which has declared @JsonTypeInfo to keep track of the type of the saved object. This saves each java object as a json object with an extra type property: {"type": "GameStateType", ...}. Like this typed serialization is achieved when reading and writing from the database.

## Session
The session data is stored in a Redis session. Since the session is no longer held in the JVM memory, the objects need to be serialized to be stored in Redis. The default would be to use Java Jdk Serialization which is byte stream based. To make session data readable if neccessary, I went with json based serialization here as well.
In this case it is a bit different since the session types all data with type java Object. So in this case serialization through the subtype of game types is not as easily achievable. This is why the serialization happens with its own Redis Serializer which serilizes all data according to jackson default typing, since this excludes records (which all of my DTOs are), a custom wrapper was necessary to properly serialize records.
Also spring session security is used in this project, which also needs their own security modules.