# 2. Anonymity Attacks and Limits (Research Overview)

This chapter summarizes **publicly documented, academic-level** categories of risk to help defenders and researchers understand the limits of anonymity. It is not an operational guide.

## Threat Model
Tor aims to protect against **local or partial observers**. It does **not** claim to protect against a **global passive adversary** who can monitor large portions of the network.

## Categories of Weakness

### 1. Traffic Correlation / Confirmation
If an adversary sees traffic entering and leaving the network, timing and volume patterns can be correlated. Research on this has been extensive; defenses are limited by Tor's low-latency design.

### 2. Malicious or Compromised Relays
Adversary-run relays can observe a fraction of circuits. Mitigations include guard selection, bad-relay detection, and directory authority monitoring.

### 3. Application-Layer Leaks
Many real-world deanonymizations arise from outside Tor: browser exploits, misconfigured software, or plugins that bypass the proxy and reveal a real IP address.

### 4. Website Fingerprinting
Machine-learning models try to infer which site a user visited from encrypted traffic patterns. Results vary in realism; defenses are an active research area.

### 5. Denial-of-Service and Resource Attacks
Attacks on relays or onion services can disrupt availability or push users toward weaker paths.

### 6. Human and Operational Error
Historically the most common cause of identification: reusing handles, leaking personal details, poor separation of identities, payment traces, and server misconfiguration.

## Lessons for Defenders
- Anonymity tools reduce risk but do not eliminate it
- Threat modeling matters: define **who** you are hiding from
- Layered security beats reliance on a single tool

## Further Reading
See [further-reading.md](../resources/further-reading.md) for academic and official sources.
