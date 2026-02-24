## Chats

- GET chats/{id} --> returns list of messages associated with chat
- DELETE chats/{id} --> clear Message History
- GET allChats/ --> returns List Chat Objects, each with most recent message
- GET chats/{id}/export --> export specific chat

## Contacts 

- POST contacts/{contact_json_body} --> create new contact
- DELETE contacts/{id} --> delete Contact along with associated chat
- POST contacts/{id}/alias/{alias_string} --> set alias

## Messages

- DELETE chats/{c_id}/messages/{m_id} --> delete specific message from chat
- POST chats/{id}/messages/{message_json_body} --> POST Message to chat (aka send message, this is where the network fun happens)

## User
- POST login/
- POST register/