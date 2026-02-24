# Requirements & Use Cases

## 1. Personas
To ensure that Aether's architecture and features align perfectly with the target audience's high-security needs, we define the following core personas based on distinct threat models.

### Persona 1: Elena, the Investigative Journalist & Whistleblower
* **Background:** An investigative journalist working on high-profile corruption cases involving state actors. She frequently communicates with anonymous sources.
* **Technical Skill Level:** Moderate to High. She understands operational security (OpSec) but is not a software engineer.
* **Threat Model:** Extreme. Her adversaries include nation-state intelligence agencies capable of monitoring ISPs, performing traffic analysis, and coercing tech companies to hand over metadata.
* **Pain Points with Current Solutions:** Even end-to-end encrypted (E2EE) messengers like Signal require a phone number (linking identity) and leave a centralized metadata trail (social graph) that can be subpoenaed.
* **Goals with Aether:** Needs a tool that leaves absolutely zero metadata, requires no phone number or email to register, and hides the fact that she is communicating with a specific source.

### Persona 2: Alex, the Privacy Advocate & Tech Enthusiast
* **Background:** A software engineer and privacy activist who strongly believes in the right to digital privacy, open-source software, and the decentralization of the web.
* **Technical Skill Level:** Expert. Runs his own Linux servers, contributes to open-source projects, and regularly uses Tor.
* **Threat Model:** Moderate. Not actively targeted by state actors, but heavily opposed to corporate mass surveillance, data brokering, and central points of failure.
* **Pain Points with Current Solutions:** Dislikes relying on centralized servers for routing and the closed ecosystem of many modern communication platforms. Is frustrated by the lack of true P2P alternatives that do not leak IP addresses via WebRTC.
* **Goals with Aether:** Wants a daily-driver communication tool for his close circle that is fully open-source, mathematically secure, and strictly P2P without relying on any middleman.

### Persona 3: Tariq, the Activist in a Restrictive Regime
* **Background:** A human rights activist living in a country with heavy internet censorship, state-controlled ISPs, and strict surveillance.
* **Technical Skill Level:** Moderate. Knows how to use VPNs and Tor to bypass firewalls, but relies on software working reliably out-of-the-box.
* **Threat Model:** High. His local ISP actively blocks VoIP traffic, popular messenger protocols, and physical tracking is a severe risk.
* **Pain Points with Current Solutions:** Standard secure messengers are often blocked at the DNS or IP level by the state firewall. Conventional P2P solutions usually leak IPs, making him physically traceable.
* **Goals with Aether:** Needs a messenger that bypasses national firewalls (via Tor Hidden Services), obfuscates the type of traffic, and unequivocally protects his physical location (IP address) from both his ISP and malicious peers.

## 2. Actors

In the context of Aether's fully decentralized peer-to-peer (P2P) architecture, the system boundaries are strictly defined around the single, local client instance. Unlike traditional client-server models, there is no centralized backend. The following actors interact with the local Aether system:

### Primary Actor
* **Local User:** The physical person interacting with the local Aether client through the Graphical User Interface (GUI). This actor initiates all primary use cases, such as generating a cryptographic identity, managing connections (via Onion addresses), composing text messages, and initiating voice calls. The system aims to provide a seamless and secure experience for this actor without requiring deep technical knowledge of the underlying cryptography and infrastructure.

### Secondary (External) Actors
* **Remote Peer:** Represents the communication partner operating their own independent instance of the Aether client. From the perspective of the local system, the Remote Peer is an external entity that receives outbound communication and initiates inbound requests (e.g., incoming messages or call requests). Following a strict zero-trust architecture, the local system must cryptographically authenticate and sanitize all inputs received from this actor.
* **Tor Network (Local Tor Daemon):** The underlying anonymization infrastructure. To enforce "Security by Design" and prevent IP leaks, the Aether client never communicates directly with the public internet. Instead, it delegates all network interactions to the Tor network actor (via a SOCKS5 proxy and the Tor Control Port). This external actor is responsible for establishing and advertising Tor Hidden Services (Onion Services), routing traffic securely, providing transport-layer encryption, and obfuscating metadata.

## 3. Use Cases

The following Use Cases describe the core functional workflows of the Aether client. Given the fully decentralized nature of the system, all workflows refer to the interaction of the Local User with their local client, the Tor Network, and the Remote Peer.

### UC-01: Generate Cryptographic Identity (Bootstrapping)
* **Actors:** Local User, Tor Network
* **Description:** Upon the first launch of the application, the system locally generates an asymmetric key pair (e.g., ED25519) and configures a Tor Hidden Service (Onion Service) via the local Tor daemon. The resulting V3 Onion address is assigned to the Local User as their persistent, pseudonymous "Aether ID" and is stored locally encrypted.

### UC-02: Add Contact (Out-of-Band Exchange)
* **Actors:** Local User
* **Description:** The Local User manually enters the Onion address (Aether ID) of a potential communication partner (e.g., via copy-paste or QR code scan) after it has been exchanged via a secure, external channel (out-of-band). The system saves the contact locally. Deliberately, *no* network-based search query is performed to prevent metadata leaks.

### UC-03: Establish P2P Connection (Handshake)
* **Actors:** Local User (implicit), Tor Network, Remote Peer
* **Description:** As soon as a chat is opened, the system initiates a connection to the Remote Peer's Hidden Service via the Tor Network. Both clients perform a mutual cryptographic handshake (e.g., based on the Noise protocol or Double Ratchet) to establish Perfect Forward Secrecy (PFS) for the subsequent session.

### UC-04: Send Text Message
* **Actors:** Local User, Tor Network, Remote Peer
* **Description:** The Local User composes a message. The system encrypts the message with the negotiated session key (End-to-End Encryption) and sends it directly to the Remote Peer's client via the existing, anonymized Tor connection.

### UC-05: Receive Text Message
* **Actors:** Remote Peer, Tor Network, Local User
* **Description:** The system receives an incoming data transmission from the Remote Peer via its own Tor Hidden Service. It authenticates the sender, decrypts the message locally, and displays it to the Local User in the Graphical User Interface (GUI).

### UC-06: Initiate P2P Voice Call
* **Actors:** Local User, Tor Network, Remote Peer
* **Description:** The Local User starts a voice call. The system signals the call request encrypted over the existing Tor connection. Audio data is compressed and routed exclusively through the Tor circuit. *Security Context:* Direct UDP connections (as in standard WebRTC/STUN/TURN) are deliberately avoided, as this would leak the IP address (Strict IP Leak Prevention).

### UC-07: Accept / Reject Voice Call
* **Actors:** Remote Peer, Tor Network, Local User
* **Description:** The system registers an incoming call signal from the Remote Peer and informs the Local User visually/acoustically. The Local User can accept the call (audio streaming over Tor begins) or reject it.

### UC-08: Disconnect and Delete Contact
* **Actors:** Local User
* **Description:** The Local User removes a contact. The system permanently deletes the associated Onion address and the corresponding cryptographic key material of the Remote Peer from local storage. Future connection attempts from this Onion address are silently dropped by the local Tor daemon or application logic.

### UC-09: Clear Chat History
* **Actors:** Local User
* **Description:** The Local User deletes the message history with a specific contact. The system securely overwrites the corresponding local database entries. *Security Context:* Since this is a decentralized system, this only affects local storage; the history on the Remote Peer's device remains untouched.

### UC-10: Export Encrypted Backup (Secure Export)
* **Actors:** Local User
* **Description:** The Local User initiates an export of their identity (Private Key), contacts, and optionally the chat history. To prevent forensic leaks, the system enforces the entry of a strong password and exports the data exclusively as a symmetrically encrypted archive (e.g., AES-256-GCM).

### UC-11: Verify Message Delivery (Delivery ACK)
* **Actors:** System (Local), Remote Peer, Tor Network
* **Description:** After sending a message (UC-04), the system waits for a cryptographically signed Acknowledgement (ACK) from the Remote Peer. To complicate timing analysis and presence leaks (online status), the system processes these ACKs in the background without reporting the exact latency to the Local User. The message status in the GUI merely changes to "Delivered".

### UC-12: View New Messages Asynchronously
* **Actors:** Local User
* **Description:** The Local User opens the GUI after the system has been running in the background (as a daemon). The system aggregates all messages received and locally decrypted via the Tor Hidden Service, visually marks the corresponding chats as "unread," and sorts them chronologically without actively informing the Remote Peer (no automatic "read receipts").