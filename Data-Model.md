# Data Model

## ER-Diagram

```mermaid

erDiagram
    USER {
        UUID id PK
        String onion_address UK
        String username UK
        String alias "Fallback: username"
        String password_hash
        String private_key "Encrypted"
    }
    
    CONTACT {
        UUID id PK
        String onion_address
        String alias
    }
    
    CHAT {
        UUID id PK
    }
    
    MESSAGE {
        UUID id PK
        Text content
        DateTime timestamp
        Enum status
    }

    USER ||--o{ CONTACT : "has"
    USER ||--o{ CHAT : "owns"
    
    CHAT }|--|{ CONTACT : "includes_peer"
    CHAT ||--o{ MESSAGE : "contains"
    
    USER ||--o{ MESSAGE : "sends (XOR)"
    CONTACT ||--o{ MESSAGE : "sends (XOR)"
```

## Database Schema

```SQLite

-- Table for local users (multi-tenancy on the same system)
CREATE TABLE "user" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "onion_address" TEXT NOT NULL,
    "username" TEXT NOT NULL,
    "alias" TEXT, -- Can be NULL. Application logic should use username as fallback.
    "password_hash" TEXT NOT NULL, -- Cryptographic hash (e.g., Argon2id or bcrypt)
    "private_key_encrypted" TEXT NOT NULL, -- Encrypted Tor Private Key
    CONSTRAINT "uq_user_onion" UNIQUE ("onion_address"),
    CONSTRAINT "uq_user_username" UNIQUE ("username")
);

-- Table for contacts (specific to a local user)
CREATE TABLE "contact" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "user_id" INTEGER NOT NULL,
    "onion_address" TEXT NOT NULL,
    "alias" TEXT NOT NULL,
    FOREIGN KEY ("user_id") REFERENCES "user"("id") ON DELETE CASCADE,
    CONSTRAINT "uq_contact_per_user" UNIQUE ("user_id", "onion_address")
);

-- Table for chats
CREATE TABLE "chat" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "user_id" INTEGER NOT NULL,
    FOREIGN KEY ("user_id") REFERENCES "user"("id") ON DELETE CASCADE
);

-- Junction table to map m:n relationships between chats and contacts (for group chats)
CREATE TABLE "chat_contact" (
    "chat_id" INTEGER NOT NULL,
    "contact_id" INTEGER NOT NULL,
    PRIMARY KEY ("chat_id", "contact_id"),
    FOREIGN KEY ("chat_id") REFERENCES "chat"("id") ON DELETE CASCADE,
    FOREIGN KEY ("contact_id") REFERENCES "contact"("id") ON DELETE CASCADE
);

-- Table for messages
CREATE TABLE "message" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "chat_id" INTEGER NOT NULL,
    "is_local_sender" BOOLEAN NOT NULL CHECK ("is_local_sender" IN (0, 1)),
    "sender_contact_id" INTEGER, 
    "content" TEXT NOT NULL, -- Must be end-to-end and/or at-rest encrypted
    "timestamp" DATETIME DEFAULT CURRENT_TIMESTAMP,
    "status" TEXT NOT NULL,
    
    FOREIGN KEY ("chat_id") REFERENCES "chat"("id") ON DELETE CASCADE,
    FOREIGN KEY ("sender_contact_id") REFERENCES "contact"("id") ON DELETE SET NULL,
    
    -- Validation of the message status enum
    CONSTRAINT "chk_message_status" CHECK (
        "status" IN (
            'OUTGOING_CREATED', 
            'OUTGOING_ATTEMPTED', 
            'OUTGOING_RECEIVED', 
            'INCOMING_UNREAD', 
            'INCOMING_READ'
        )
    ),
    
    -- Domain integrity: If the message is not from the local user, a contact must strictly be referenced.
    CONSTRAINT "chk_sender_integrity" CHECK (
        ("is_local_sender" = 1 AND "sender_contact_id" IS NULL) OR 
        ("is_local_sender" = 0 AND "sender_contact_id" IS NOT NULL)
    )
);

-- Indices for query performance (especially important for asynchronous loading of chat histories)
CREATE INDEX "idx_message_chat_id" ON "message"("chat_id");
CREATE INDEX "idx_contact_user_id" ON "contact"("user_id");
```