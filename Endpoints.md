## Chats

### All Chats
- GET chats/ --> returns List Chat Objects, each with most recent message
```json
{
    "chats" : [
        {
            "chat_id": "1",
            "alias": "johndoe",
            "contact_id": "69",
            "last_message": {
                "message_id": "1",
                "content": "Message",
                "timestamp": "Tue Feb 24 2026 15:36:26 GMT+0100 (Central European Standard Time)",
                "sender": "user | contact",
                "status": "OUTGOING_RECEIVED | ..."
            }
        },
        {}
    ]
}
```
### One Chat
- GET chats/{chat_id} --> returns list of messages associated with chat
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
- DELETE chats/{chat_id} --> clear Message History

## Contacts 

- POST contacts/ --> create new contact
```json
{
    "alias": "johndoe",
    "onion_adress": "*.onion"
}
```
- DELETE contacts/{contact_id} --> delete Contact along with associated chat

- POST contacts/{contact_id} --> set alias to new value after contact is created
```json
{
    "alias": "new Alias"
}
```
## Messages

- DELETE messages/{m_id} --> delete specific message from chat

- POST messages/ --> POST Message to chat (aka send message, this is where the network fun happens)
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

## Exports
- GET export/chats/ --> export all chats
- GET export/chats/{chat_id}--> export specific chat
- GET export/contacts/ --> export all contacts
- GET export/ --> export everything