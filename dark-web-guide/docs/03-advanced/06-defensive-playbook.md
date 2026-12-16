# 6. Defensive Playbook for Organizations

## Prevention
- Enforce **multi-factor authentication** (preferably phishing-resistant)
- Unique passwords with a password manager; monitor breach exposure
- Least-privilege access and strong offboarding
- Patch management and endpoint detection and response (EDR)
- Data classification, encryption, and egress monitoring

## Detection
- Monitor for compromised credentials tied to your domains
- Alert on anomalous logins and mass data access
- Subscribe to reputable threat-intelligence feeds
- Optionally restrict or log Tor usage on corporate networks per policy (many organizations block known Tor entry and exit nodes on managed networks)

## Response (If Data Appears for Sale or Leaked)
1. Verify the claim (samples, hashes, internal log correlation)
2. Contain: reset credentials, revoke tokens, isolate affected systems
3. Engage legal, communications, and, where appropriate, law enforcement
4. Notify regulators and affected individuals as required (e.g., GDPR, state breach laws)
5. Conduct root-cause analysis and track lessons learned

## Awareness Training
Teach staff to recognize phishing, credential reuse risks, and social engineering, which are the most common sources of dark-web-traded data.

## Metrics
- Mean time to detect and respond
- Percentage of accounts with MFA
- Number of exposed credentials remediated
- Phishing-simulation click rate
