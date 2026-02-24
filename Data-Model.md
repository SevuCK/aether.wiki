# Data Model (Database)
* local User
  * onion address
  * alias / username
* Contact
  * onion address
  * alias
  * user (that the contact belongs to)
* Chat
  * local user
  * peer(s) (contacts)
* Message
  * content
  * timestamp
  * status
  * sender
  * chat (that the message belongs to)
  * read (Added from Chris, to signal the user if a message is new)

TODO: Create ER diagram and DB schema.

# Data Model (Frontend)
