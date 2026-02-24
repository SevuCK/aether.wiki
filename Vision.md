# Vision

## 1. Summary of the Vision (Elevator Pitch)
This section outlines the core value proposition of Aether.

* **Target Audience:** Privacy-conscious individuals, whistleblowers, and journalists who require absolutely secure and anonymous real-time communication.
* **Solution:** Aether is a fully decentralized peer-to-peer (P2P) chat and calling client.
* **Technology & Differentiation:** Unlike conventional messengers, Aether routes all communication exclusively through the Tor network (Hidden Services). This not only provides end-to-end encryption (E2EE) but also strictly avoids any metadata generation (who is communicating with whom and when) and prevents IP leaks. There are no central relay servers that could be compromised, subpoenaed, or monitored.

## 2. Description of the Problem (Problem Statement)
This section justifies the necessity of Aether's existence from a scientific and architectural standpoint.

* **The Issue with Metadata:** Current messengers (even those featuring E2EE, such as Signal or WhatsApp) leave metadata on central servers. This metadata can be exploited to construct social graphs and de-anonymize users.
* **Central Infrastructure as a "Single Point of Failure":** Traditional systems rely on centralized servers for message routing. These servers are highly vulnerable to state censorship, data requests, and cyberattacks.
* **Lack of IP Anonymity:** In standard P2P protocols (like default WebRTC configurations), the IP address of the communication partner is often leaked, allowing for the physical localization of users.
* **Conclusion for Aether:** The fundamental problem is the absence of a user-friendly client for text and voice communication that strictly enforces "Security by Design" and "Privacy by Default" through the mandatory use of Tor Hidden Services.

## 3. System Boundaries (Out of Scope / What the software does not do)
Clearly defining the system boundaries is crucial to maintain a realistic project scope and to demonstrate a clear understanding of architectural trade-offs.

* **No Asynchronous / Offline Communication:** Since Aether relies on a pure P2P connection via Tor Hidden Services without any intermediary servers, messages or calls can only be delivered when both peers are online simultaneously.
* **No Central Address Book / No Global User Search:** To prevent metadata leaks and central directories, users must establish their initial connection by exchanging cryptographic identities (e.g., Onion addresses) "out-of-band".
* **No Connection to Traditional Telephone Networks (PSTN):** There are no bridges to regular landline or mobile phone numbers, as this would immediately compromise user anonymity.
* **Latency Constraints:** The Tor network inherently adds routing latency. Aether does not guarantee the millisecond-level latencies typical of unencrypted or directly routed VoIP calls; security is strictly prioritized over performance (a conscious and necessary architectural trade-off).