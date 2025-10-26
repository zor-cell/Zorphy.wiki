# Serialization

Serialization is an important topic in the web application, since the client and server communicat by serializing and deserializing objects. The application uses different approaches in different ares, which are documented here.
Spring boot uses Jackson for serialization by default, which also is used in all aspects here.

## Database
Games can be saved to the database with their game state and result state in the jsonb format to allow for different objects for different games. The serialization happens through the subtype, which has declared @JsonTypeInfo to keep track of the type of the saved object. This saves each java object as a json object with an extra type property: {"type": "GameStateType", ...}. Like this typed serialization is achieved when reading and writing from the database.

## Session
The session data is stored in a Redis session. Since the session is no longer held in the JVM memory, the objects need to be serialized to be stored in Redis. The default would be to use Java Jdk Serialization which is byte stream based. To make session data readable if neccessary, I went with json based serialization here as well.
In this case it is a bit different since the session types all data with type java Object. So in this case serialization through the subtype of game types is not as easily achievable. This is why the serialization happens with its own Redis Serializer which serilizes all data according to jackson default typing, since this excludes records (which all of my DTOs are), a custom wrapper was necessary to properly serialize records.
Also spring session security is used in this project, which also needs their own security modules.

## REST
All requests are deserialized with Jackson with a custom object mapper implementation.