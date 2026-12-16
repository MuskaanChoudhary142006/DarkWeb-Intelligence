# 1. How Tor Works

## Onion Routing in Brief
Your traffic is wrapped in **multiple layers of encryption** and sent through **three relays**. Each relay removes one layer and knows only the previous and next hop.

```
You ──► Guard (Entry) ──► Middle ──► Exit ──► Destination
        knows you         knows      knows the
        not the dest.     neither    dest, not you
```

## The Three Relay Roles
| Relay | Knows | Does not know |
|-------|-------|---------------|
| Guard | Your IP address | The final destination |
| Middle | Guard and exit | You and the destination |
| Exit | The destination (and plain traffic if not HTTPS) | Your IP address |

## Circuits
- A **circuit** is the path through the three relays.
- Circuits are rebuilt periodically (roughly every 10 minutes for new connections).
- Different sites may use different circuits.

## Important Notes
- Tor protects **network-level identity**, not what you type into a site.
- Exit relays can see unencrypted traffic; prefer HTTPS.
- Tor is slower than direct browsing because of the extra hops.

## Tor Browser
A hardened Firefox-based browser configured to:
- Route traffic through Tor
- Reduce fingerprinting (uniform window size, limited APIs)
- Isolate sites from one another
- Offer **security levels** (Standard, Safer, Safest)

Download only from the official Tor Project website and verify the signature where possible.
