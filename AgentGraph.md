AgentGraph is a protocol for composing agents from open knowledge graphs. 

## Nostr integration

1. **[NIP-01: Basic Protocol Flow](https://github.com/nostr-protocol/nips/blob/master/01.md)**

   - Defines how **events**, **subscriptions**, and **messages** are structured and exchanged between clients and relays.
   - Everything else builds on this.

2. **[NIP-28: Public Chat](https://github.com/nostr-protocol/nips/blob/master/28.md)**

   - Enables chatrooms/channels (`kind 40–44` events).
   - Useful for **real-time collaboration**, letting OSINT investigators brainstorm and share ephemeral updates within a specific channel.

3. **[NIP-32: Labeling](https://github.com/nostr-protocol/nips/blob/master/32.md)**

   - Introduces **kind `1985`** for labeling events or users with tags like “verified,” “disputed,” “sensitive,” etc.
   - Perfect for marking OSINT data with curated statuses (e.g. “Needs Confirmation,” “Official Source,” “Potential Psyop,” etc.).

3. **[NIP-44: Encrypted Payloads](https://github.com/nostr-protocol/nips/blob/master/44.md)**

   - **Encrypt Anything**: Data payloads can be securely encrypted and attached to events.
   - **Versioned Algorithms**: Supports multiple encryption standards for flexibility and future-proofing.

4. **[NIP-56: Reporting](https://github.com/nostr-protocol/nips/blob/master/56.md)**

   - Uses **kind `1984`** to flag or report events.
   - OSINT participants might report suspicious data or malicious attempts at disinformation.

5. **[NIP-57: Lightning Zaps](https://github.com/nostr-protocol/nips/blob/master/57.md)**
   - Adds tipping/micropayment capability (Zaps) so that users can send **Bitcoin** to an event or pubkey.
   - Ideal for **rewarding** high-quality OSINT findings.