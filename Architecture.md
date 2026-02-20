# Components
* Frontend
  * Frameless browser window (Electron)
  * Takes inputs from user via GUI and creates REST-API calls to the middleware from those
  * Requests data from the middleware to display to the user via the same REST-API
* Middleware
  * Flask server that exposes a REST-API to the frontend
    * Receives API calls and implements functionality via calls to the network layer and database
  * Handles user-independent actions (resending messages that could not be delivered, receiving messages, waiting for calls)
* Database
  * SQLite
  * Data persistance
  * Data Model
* Network layer
  * wrapper around TOR module
  * handles interactions with network (sending/receiving messages, acknowledgements, audio streams, call setup)