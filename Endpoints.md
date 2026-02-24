## Chats

- GET chats/{id} --> returns list of messages associated with chat
- DELETE chats/{id} --> clear Message History
- GET allChats/ --> returns List Chat Objects, each with most recent message
- GET chats/{id}/export --> export specific chat

## Contacts 

- POST contacts/ --> create new contact
- DELETE contacts/{id} --> delete Contact along with associated chat
- POST contact/{id}/alias --> set alias
(- GET contact/{id}/alias --> get alias) might not need it since it's included in contact

## Messages

- DELETE chats/{c_id}/messages/{m_id} --> delete specific message from chat
- POST chats/{id}/messages/ --> POST Message to chat (aka send message, this is where the network fun happens)

## User
- POST login/
- POST register/