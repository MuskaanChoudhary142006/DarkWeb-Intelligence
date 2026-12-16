# 3. Cyber Threat Intelligence on the Dark Web

## Why Organizations Monitor It
- Detect leaked credentials and stolen data
- Spot discussion of planned attacks against the company or sector
- Track ransomware group activity and leak sites
- Observe trends in malware and fraud tooling

## Sources Typically Monitored
| Source type | Examples of intelligence |
|-------------|--------------------------|
| Forums | Tooling discussion, access sales, reputation systems |
| Marketplaces | Credential or data listings (monitored by vendors, not purchased by defenders) |
| Ransomware leak sites | Victim announcements, data-leak timelines |
| Paste sites and chat channels | Leaked credentials and dumps |

## Intelligence Cycle
1. **Direction:** define intelligence requirements (e.g., "Are our employees' credentials exposed?")
2. **Collection:** automated monitoring and vetted vendor feeds
3. **Processing:** normalize, deduplicate, translate
4. **Analysis:** assess credibility, relevance, and impact
5. **Dissemination:** tailored reports to SOC, IR, legal, executives
6. **Feedback:** refine requirements

## Frameworks and Standards
- **MITRE ATT&CK:** map observed behaviors to techniques
- **STIX/TAXII:** structured sharing of threat data
- **Diamond Model** and **Cyber Kill Chain** for analysis
- **Traffic Light Protocol (TLP):** controls how intelligence may be shared

## Practical Outputs
- Credential reset campaigns when employee data is found
- Blocking indicators of compromise (IOCs)
- Executive and brand protection alerts
- Incident-response triggers when data leaks appear

## Caveats
- Claims by criminals are often exaggerated or false; **verify before acting**
- Never pay for data or engage with criminals without legal and law-enforcement guidance
- Collection must follow law, policy, and ethics (see chapter 5)
