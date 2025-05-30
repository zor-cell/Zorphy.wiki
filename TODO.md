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
  Some projects require WebSockets. The backend provides Websocket server endpoint, with which socket clients can connect to. Spring Boot supports Webscokets.


