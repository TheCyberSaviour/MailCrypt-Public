Secure Email Communication System
A documentation-led email security project covering secure email architecture, encryption, sender authentication, attachment integrity, account protection, filtering, and user awareness. The accompanying report combines security concepts with practical demonstrations using a personal Gmail setup and a sample home-network assessment.

Author: M. Hassan Shaikh
Project format: Research, configuration walkthroughs, and practical demonstrations
Main document: [SecureEmailCommunicationSystem.pdf](./SecureEmailCommunicationSystem.pdf)
Overview
This project explores ways to strengthen email security across transmission, account access, and message handling. The report focuses on freely available tools and practical security measures, with the stated aim of improving a personal Gmail setup and raising family awareness of email risks arising from misconfiguration or unsafe practices.

The practical sections document a PGP email exchange using FlowCrypt and Gmail, review of account-security settings, network discovery with Nmap/Zenmap, inspection of SPF/DKIM/DMARC results, SHA-256 verification of an encrypted attachment, and Gmail filtering rules.
Scope: This repository is a security research and demonstration document. It is not a deployable email service, a custom encryption implementation, or a production email security gateway. The report does not include application source code or an automated security platform.

Project objectives
- Understand the main components and protocols involved in email delivery.
- Distinguish transport encryption (TLS) from end-to-end email encryption (PGP/OpenPGP and S/MIME).
- Demonstrate encrypted email exchange and public-key handling with FlowCrypt and Gmail.
- Review account protections such as two-step verification, active sessions, and connected applications.
- Inspect sender-authentication results using SPF, DKIM, and DMARC.
- Demonstrate attachment-integrity checking with SHA-256 hashes.
- Explore email filtering, secure email gateways, data-loss prevention, and user-awareness practices.
Practical demonstrations documented
1. PGP end-to-end email encryption
The report walks through setting up FlowCrypt as a browser extension for Gmail, protecting a private key, obtaining and importing a recipient's public key, and exchanging encrypted messages between two Gmail accounts. Screenshots document the key exchange and encrypted-message workflow.
2. Email-account security review
The report reviews Gmail account protections and security visibility, including two-step verification, logged-in devices and account activity, and connected applications or services.
3. Home-network and router assessment
A sample infrastructure assessment documents router security settings and network controls, including wireless authentication/encryption options, parental controls, firewall settings, and denial-of-service protections. Nmap and its Zenmap graphical interface are shown for discovering hosts on the local network.
4. SPF, DKIM, and DMARC inspection
The report explains the roles of SPF, DKIM, and DMARC and demonstrates checking message-authentication results in Gmail using Show original. It includes examples of passing results and a sample SPF failure investigated with DNS lookup and MXToolbox-style diagnostic tools. The report discusses possible record corrections; it does not document administering DNS for a domain owned by the project author.
5. Attachment integrity with SHA-256
A sample file is hashed, sent as an encrypted attachment using FlowCrypt, and accompanied by its hash value in a separate email. The recipient downloads the attachment, calculates its hash independently, and compares the result to check whether the file changed during handling. The report also mentions VirusTotal as an additional attachment-scanning option.
6. Gmail filtering
The report demonstrates creating and testing a Gmail filter to handle selected messages according to configured criteria.
Topics covered in the report
In addition to the practical exercises, the document provides background and recommendations on:
- Email architecture and the roles of MUAs, MSAs, MTAs, and MDAs.
- SMTP, POP3, and IMAP.
- TLS/STARTTLS transport protection and end-to-end encryption approaches, including PGP/OpenPGP and S/MIME.
- Email authentication and domain records: SPF, DKIM, and DMARC.
- Secure email gateways, spam and malware filtering, and data loss prevention (DLP).
- Phishing awareness, user training, incident response, and account-access controls.
- Email-security policy considerations and Zero Trust principles.
- Privacy and security frameworks discussed in the report, including GDPR, CCPA/CPRA, HIPAA, ISO 27001, PCI DSS, and SOC 2.
These sections are educational coverage and recommendations. The report does not show deployment of an enterprise email gateway or DLP platform, nor does it establish regulatory compliance or certification.
Tools and technologies
Shown in the practical walkthroughs
- Gmail and Mozilla Firefox
- FlowCrypt for PGP email encryption
- Nmap and Zenmap for local-network host discovery
- PowerShell and SHA-256 file hashing
- nslookup.io and MXToolbox for DNS and email-authentication checks
Also discussed or listed as options
The report also references tools and services such as Proton Mail, Tutanota, Thunderbird, Gpg4win, OpenSSL, ClamAV, VirusTotal, SpamAssassin, Bitwarden, KeePass, Authy, VirtualBox, VMware, and commercial email-security/DLP products. Their inclusion in the report should not be interpreted as evidence that each one was installed or deployed as part of the practical work.
Report guide
Page numbers below refer to the PDF page numbers.
Section	PDF pages	Main contents
Email Security Architecture	5–15	Email components, protocols, infrastructure, router assessment, Nmap/Zenmap
Email Encryption	17–34	TLS, end-to-end encryption, PGP/OpenPGP, S/MIME, email-client options
Implementation of PGP Encryption	36–53	FlowCrypt setup, public-key exchange, encrypted email demonstration
Email Authentication	55–65	Account-security review, SPF, DKIM, and DMARC
Authenticating Emails	67–76	Gmail header checks and investigation of an SPF failure
Integrity and Tamper-Proofing	78–84	Digital signatures, SHA-256 hashes, encrypted attachment verification
Secure Email Gateway	86–96	Email filtering, gateway concepts, threat detection, DLP
User Training and Awareness	98–99	Phishing awareness and ongoing training
Policy and Compliance	101–108	Privacy regulations, incident response, access controls, Zero Trust
Tools and Resources	110–112	Tools and further-reading links listed in the report
Conclusion	114	Summary of the project's security practices and user-awareness themes


Repository contents
Place the PDF in the repository root with the filename shown below so the link near the top of this README works:
.
├── README.md
└── SecureEmailCommunicationSystem.pdf
To explore the project, start with the PDF and use the report guide above to navigate to a specific topic or demonstration. This repository does not have software installation or runtime instructions because the supplied project is a report and set of walkthroughs rather than an executable application.
Limitations and interpretation
- The PGP workflow uses the FlowCrypt browser extension with Gmail; it is not a custom-built cryptographic implementation or mail server.
- The network and account screenshots document a sample/personal assessment, not a third-party penetration test or independent security audit.
- Secure email gateways, AI-based detection, DLP, organizational policies, and Zero Trust are covered as concepts and recommendations; the report does not demonstrate deploying those enterprise systems.
- SPF/DKIM/DMARC material focuses on understanding and checking authentication results, including a sample SPF issue. It should not be read as evidence that DNS records for a project-owned domain were configured.
- The report's references to privacy regulations and security standards are educational. They are not legal advice, an audit, or a claim of certification or compliance.
- Email-provider interfaces and third-party tools can change. Check current vendor documentation before following configuration steps on a live account or network.
