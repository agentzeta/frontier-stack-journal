---
title: What the December Cryptography Warning Actually Says
deck: The distinction between new research, practical attacks and standards remains essential.
category: Security
date: 2026-12-03
---

On 2 December 2026, the US Office of the National Cyber Director, NSA and CISA issued a joint statement concerning recent advances in cryptography and cybersecurity. The NSA separately urged accelerated post-quantum transition for National Security Systems.

The joint statement assessed that the recent advances did not constitute an immediate widespread threat to the cryptography concerned. The separate migration announcement addressed the urgency of preparing national-security infrastructure. These statements are compatible: a long transition can warrant action before an attack becomes practical.

A theoretical result may change the estimated cost of an attack without making that attack feasible today. Its significance depends on the construction, parameters, computational resources and assumptions involved. Neither announcement establishes that all deployed cryptography or standardised post-quantum algorithms have been broken.

NIST approved three post-quantum standards in August 2024: ML-KEM for establishing shared keys, and ML-DSA and SLH-DSA for digital signatures. They address different functions. The existence of an approved signature standard does not mean that a network's key establishment, stored data and software authentication all employ it.

Cryptographic change has historically involved more than replacing mathematical algorithms. Interoperability, deployed devices, certificate chains and software compatibility affect the rate at which standards can be adopted. NIST's migration project explicitly addresses discovering cryptographic use and prioritising transitions.

The December statements illustrate a broader feature of security policy: uncertainty about future capabilities must be considered alongside the present cost and duration of infrastructure change. They do not settle the research questions. They establish that those questions have acquired greater public-policy significance.

## Sources

- [NSA, ONCD and CISA joint statement, 2 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [NSA, Immediate Transition to PQC, 2 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [NIST, Approval of three FIPS, August 2024](https://www.nist.gov/news-events/news/2024/08/announcing-approval-three-federal-information-processing-standards-fips)
