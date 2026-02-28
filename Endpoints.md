## Chats

### All Chats
- GET allChats/ --> returns List Chat Objects, each with most recent message
```json
{
    "chats" : [
        {
            "chat_id": "1",
            "alias": "johndoe",
            "contact_id": "69",
            "last_message": {
                "content": "Nachricht",
                "timestamp": "Tue Feb 24 2026 15:36:26 GMT+0100 (Central European Standard Time)",
                "status": "INCOMING_UNREAD | ..."
            }
        },
        {}
    ]
}
```
### One Chat
- GET chat {chat_id} --> returns list of messages associated with chat
```json
{
    "chat_id": "1",
    "messages": [
        {
            "message_id": "1",
            "content": "Message",
            "timestamp": "Tue Feb 24 2026 15:36:26 GMT+0100 (Central European Standard Time)",
            "sender": "user | contact",
            "status": "OUTGOING_RECEIVED | ..."
        },
        {}
    ]
}
```
- DELETE chat {chat_id} --> clear Message History
```json
{
    "chat_id": "2",
    "message_id": "511"
}
```
- GET chat/export {chat_id}--> export specific chat
```json
{
    "chat_id": "2"
}
```

## Contacts 

- POST contacts {contact_json_body} --> create new contact
```json
{
    "alias": "johndoe",
    "onion_adress": "*.onion"
}
```
- DELETE contacts {contact_id} --> delete Contact along with associated chat
```json
{
    "contact_id": "1"
}
```
- POST contacts/alias/{alias_string, contact_id} --> set alias to new value after contact is created
```json
{
    "contact_id": "22",
    "alias": "new Alias"
}
```
## Messages

- DELETE chats/messages/{c_id, m_id} --> delete specific message from chat
```json
{
    "chat_id": "2",
    "message_id": "511"
}
```
- POST chats/messages/{message_json_body} --> POST Message to chat (aka send message, this is where the network fun happens)
```json
{
    "chat_id": "1",
    "message": {
        "content": "Message",
        "timestamp": "Tue Feb 24 2026 15:36:26 GMT+0100 (Central European Standard Time)"
    }
}
```
- Response Object of POST
```json
{
    "message_id": "123"
}
```
## User (tbd wenn Usermanagement klar ist)
- POST user/login/
- POST user/register/
- GET user/existing  --> check ob ein Nutzer in der User Tabelle existiert