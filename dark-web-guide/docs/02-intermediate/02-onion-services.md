# 2. Onion Services (.onion)

## What They Are
Onion services (formerly "hidden services") let a server be reachable **without revealing its IP address**, and let clients connect **without leaving Tor**.

## Why They Exist
- Hide server location
- End-to-end encryption by design (the address is derived from a public key)
- Avoid exit relays entirely, since traffic stays inside the Tor network

## Address Format
- **v3 addresses:** 56 characters + `.onion`, derived from an ed25519 public key
- **v2 addresses (16 characters):** deprecated and no longer supported

## Connection Flow (Simplified)
1. The service picks **introduction points** and publishes a descriptor to the **hidden service directories**.
2. The client fetches the descriptor and chooses a **rendezvous point**.
3. The client asks an introduction point to tell the service to meet at that rendezvous point.
4. Both sides build circuits to the rendezvous point and communicate. Neither learns the other's IP.

## Legitimate Examples
- Onion mirrors of major news sites and platforms
- SecureDrop instances for whistleblowers
- Privacy-focused email and chat services

## Security Tip
Phishing is common: attackers register look-alike addresses. Always obtain onion links from the **official** site of the service (many publish their onion address on their clearnet page).
