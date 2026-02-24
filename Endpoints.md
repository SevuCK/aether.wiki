## Chats

### All Chats
- GET allChats/ --> returns List Chat Objects, each with most recent message

### One Chat
- GET chat {chat_id} --> returns list of messages associated with chat
- DELETE chat {chat_id} --> clear Message History
- GET chat/export {chat_id}--> export specific chat

## Contacts 

- POST contacts {contact_json_body} --> create new contact
- DELETE contacts {contact_id} --> delete Contact along with associated chat
- POST contacts/alias/{alias_string, contact_id} --> set alias to new value after contact is created

## Messages

- DELETE chats/messages/{c_id, m_id} --> delete specific message from chat
- POST chats/messages/{message_json_body} --> POST Message to chat (aka send message, this is where the network fun happens)

## User
- POST login/
- POST register/