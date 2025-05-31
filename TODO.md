Features that will be implemented in the future:
* Project page

  A page of my coding projects is displayed on the frontend. This happens with markdown .md files sent from the backend as HTML content to be displayed. 
  Each project on the client has the following properties:
  * HTML content
  * Plain Text description (The first fixed few sentences of the markdown file as text)
  * Creation date
  * Project Website URL if exists
  * Project GitHub Repo URL if exists
  Project data has to be persisted somehow. The markdown content is persisted as files, the rest should be saved in some kind of database. Data 
  storage will have to be implemented with Docker volumes. How is the database going to work in development, where no docker container has to run?

* Websocket protocol

  Some projects require Websockets. The backend provides Websocket server endpoint, with which socket clients can connect to. Spring Boot supports Websockets.

* Backend Session Management

  The backend server manages sessions for the projects? Game states for games, session information etc. for better UX.

* Backend data persistence

  The backend should persist data with a database to be able to save game results etc. The database runs on its own docker container that uses a PostgreSQL volume to persist data. This database is connected via the docker network to be used with the backend server. This ensures that the database can run in development without having to run the backend server container.

* HTTPS protocol

  The backend should use the HTTPS protocol.

* Backend Performance

  It is very important to have a well performing Spring Boot backend running. Spring Boot multithreading for intensive requests should be configured.
  * Very intensive computations (like connect 4 AI moves) happen async in their own thread pool. This doesn't block the Tomcat Server thread pool, such that other endpoints are not affected. So many requests to a computation intensive endpoint only slow this endpoint down.

* Project Migration

  All of my coding projects, that used to be hosted on static websites, are hosted with the backend and frontend server. All computations happen on the backend in Java for cleaner, more performant code. Projects that don't run on websites are only found on the projects page without a website URL.


