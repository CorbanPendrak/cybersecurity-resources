---
MOC: "[[Offensive Security Concepts MOC]]"
---
-- --

A penetration test report is important for documenting what the penetration team did for the client. Doing this well demonstrates proficiency in skill and makes a good impression on clients. Tailor the different sections to the different audiences. Take notes, especially failed methods, in a [[Penetration Test Notes Template|note]]. Proofread your report for professionalism!

Standardizing a template for each type of penetration test is useful, and setting up shell logging with timestamps is also helpful. A cover page is useful to setup. Delete placeholder information where needed.
# Statement of Confidentiality
> The contents of this document have been developed by `Your team`. `Your team` considers the contents of this document to be proprietary and business confidential information. This information is to be used only in the performance of its intended use. This document may not be released to another vendor, business partner or contractor without prior written consent from `Your team`. Additionally, no portion of this document may be communicated, reproduced, copied or distributed without the prior consent of `Your team`. 

> The contents of this document do not constitute legal advice. `Your team` offer of services that relate to compliance, litigation or other legal interests are not intended as legal counsel and should not be taken as such. 
# Executive summary
Clearly explain the risks discovered and potential effect if exploited. Be precise and concise. Since this is one of the most important sections, it should be perfected. Use metrics and avoid jargon for a nontechnical audience. Providing recommendations can be useful, but be careful of these and consider the necessity. Tell a story.
# Objectives
General goal of penetration test, like acquiring administrative access or exfiltrating data. Make this clear for someone who only receives this report. Include the type of test performed.
## Scope
Targets, domains, or specific applications to also show what is not in scope. Rules of engagement, start/end time, ...
## Contacts
Contact information for the client company and the penetration testing company. This section can also be near the top.
# Technical Findings
Use a classification system like the Common Vulnerability Scoring System (CVSS) or Common Vulnerabilities and Exposures (CVEs). Length doesn't matter as much as being clear and concise for replication. Describe the general type of vulnerabilities and where the client defenses worked. Include the MITRE ATT&CK section.

| Vuln ID      |     |
| ------------ | --- |
| Severity     |     |
| CVSS Score   |     |
| Description  |     |
| Impact       |     |
| MITRE ATT&CK |     |
## Network enumeration
## Credentials found/cracked
## Open source intelligence
For an external test, include things like public DNS, email addresses, and public resources.
# Attack path
Document successful and failed paths to show where defenses work and fail. This includes shell output, screenshots, Proof of Concepts, and more. 
## Logs
# Cleanup
Mention any necessary cleanup on their system.
# Appendices
Appendices are useful for supportive information, like exploited hosts, compromised users, artifacts, and password analysis.