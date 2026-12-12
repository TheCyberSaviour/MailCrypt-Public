# Secure Email Communication System

**Project documentation by M. Hassan Shaikh**

This repository contains a Markdown version of the project documented in the original 114-page *Secure Email Communication System* presentation. The material has been reorganized into a standalone project document so the repository does **not** need the original PDF.

## Project overview

This project explores ways to improve the security of a personal Gmail setup and the surrounding home network. It combines research, practical configuration exercises, and security-awareness material. The work covers email infrastructure, encryption during transmission, end-to-end encryption, account protection, sender authentication, message and attachment integrity, email filtering, secure email gateways, data loss prevention, user training, and security policies.

The project emphasizes freely available tools and applications. The source presentation notes that some advanced or enterprise-level features were not implemented because of cost or because free alternatives were explored.

> **Project scope:** This is a practical email-security assessment and documentation project. It is not a source-code implementation of a new email client, mail server, or hosted email platform. Enterprise products and organizational controls discussed below are research topics or recommendations unless explicitly described as part of a practical demonstration.

## Objectives

- Understand the main components and protocols involved in sending, routing, and receiving email.
- Review network and router security around the email environment.
- Explain the difference between transport encryption and end-to-end encryption.
- Demonstrate PGP-based email encryption through FlowCrypt and Gmail test accounts.
- Strengthen account access with strong passwords, two-factor authentication, and session and connected-app reviews.
- Understand SPF, DKIM, and DMARC and inspect email authentication results.
- Demonstrate attachment integrity checking with SHA-256 hashes.
- Review email filtering, secure email gateway, and data loss prevention concepts.
- Document user-awareness practices, policy considerations, and tools for email security.

## Contents

1. [Email security architecture](#1-email-security-architecture)
2. [Email encryption](#2-email-encryption)
3. [Practical PGP encryption with FlowCrypt](#3-practical-pgp-encryption-with-flowcrypt)
4. [Email account security and authentication](#4-email-account-security-and-authentication)
5. [Authenticating emails](#5-authenticating-emails)
6. [Integrity and tamper-proofing](#6-integrity-and-tamper-proofing)
7. [Secure email gateways and filtering](#7-secure-email-gateways-and-filtering)
8. [User training and awareness](#8-user-training-and-awareness)
9. [Policy, compliance, and Zero Trust](#9-policy-compliance-and-zero-trust)
10. [Tools mentioned in the project](#10-tools-mentioned-in-the-project)
11. [Resources listed in the source presentation](#11-resources-listed-in-the-source-presentation)
12. [Practical work, scope, and limitations](#12-practical-work-scope-and-limitations)
13. [Conclusion](#13-conclusion)

---

## 1. Email security architecture

### 1.1 Core email components

The project describes the following components in a typical email system:

| Component | Role described in the project |
|---|---|
| Mail User Agent (MUA) | The email client used by a person, such as Gmail, Outlook, Apple Mail, or Thunderbird. |
| Mail Submission Agent (MSA) | Checks an email for errors and security issues when it is submitted for sending. |
| Mail Transfer Agent (MTA) | Routes and transfers email between mail servers. |
| Message Delivery Agent (MDA) | Delivers an email to the recipient's mailbox. |

### 1.2 Core email protocols

- **SMTP (Simple Mail Transfer Protocol):** Used to send email from an email client to a mail server and to transfer email between mail servers.
- **POP3 (Post Office Protocol version 3):** Used to retrieve email by downloading messages from a mail server to a local device. The source presentation describes the usual POP3 behavior as removing downloaded messages from the server.
- **IMAP (Internet Message Access Protocol):** Used to access and manage messages that remain stored on the mail server.

### 1.3 Email and infrastructure security

The presentation discusses these security-related protocols and standards:

- SSL/TLS for protecting connections during email transmission.
- SPF, DKIM, and DMARC for email sender authentication and domain-level handling of authentication failures.

It also outlines four common infrastructure-delivery models:

- **Cloud-based:** Email hosted by a cloud provider, with scalability and centralized management. Examples in the presentation include Google Workspace and Microsoft 365.
- **On-premises:** An organization operates its own mail servers.
- **Hybrid:** A combination of cloud and on-premises infrastructure.
- **Managed:** A third-party provider operates and maintains the email infrastructure.

### 1.4 Infrastructure assessment

The project recommends assessing the existing environment before selecting security controls. The assessment topics include:

1. Identify the home or office router and connected devices, including computers and smartphones.
2. Understand how those devices connect to the internet.
3. Review router configuration and use WPA3 where available, or WPA2 with a strong, unique password where WPA3 is unavailable.
4. Review IP- and MAC-based device lists, access restrictions, and router parental controls.
5. Use a network-discovery tool such as Nmap, or its graphical interface Zenmap, to identify devices visible on the local network.
6. Review built-in router firewall and denial-of-service (DoS) protection settings.

The presentation discusses router authentication and encryption modes, including Open, Shared/WEP, WPA Personal, WPA2 Personal, WPA/WPA2 Personal, and enterprise modes using 802.1X. It identifies open access and legacy WEP-based modes as insecure, describes TKIP as weak, and recommends WPA3 or WPA2 with a strong unique password.

### 1.5 Router controls discussed

**Parental controls** are presented as a way to manage access centrally across connected devices, filter content, schedule internet access, and set screen-time limits. The source also mentions monitoring and reporting as potential benefits.

**Router firewalls** are described as controls that can:

- Block unauthorized network access using configured rules.
- Filter unwanted or malicious traffic.
- Restrict port access.
- Reduce exposure of personal data to unwanted traffic.

**DoS protection** is discussed as a way to reduce service disruption and network overload by blocking malicious or excessive requests while allowing legitimate traffic.

The source presentation includes an example network assessment using Nmap/Zenmap and screenshots of router settings. Specific local-network addresses shown in the original material have intentionally not been reproduced here.

## 2. Email encryption

Email may contain text, attachments, and other multimedia. Encryption transforms readable plaintext into ciphertext using cryptographic keys so that only a party with the required key can recover the protected content.

The project distinguishes two broad forms of email encryption:

### 2.1 Transport encryption: SSL/TLS

Transport Layer Security (TLS) protects the communication channel between systems. The presentation explains that TLS is commonly used by email services and clients, but that transport encryption protects the connection rather than providing end-to-end protection of the message contents.

The source discusses the `STARTTLS` command, which allows a compatible email connection to upgrade to TLS when the client and server are configured to support it. It gives these common port examples:

- **Port 465:** Implicit TLS.
- **Port 587:** Explicit TLS / message submission with a STARTTLS upgrade.

The presentation describes two connection behaviors:

- **Implicit or forced TLS:** If a secure connection cannot be established, the transfer is not allowed to proceed.
- **Explicit or opportunistic TLS:** The connection attempts to upgrade to TLS; the source notes that a message may otherwise be transferred without an encrypted channel if the receiving side does not support the secure connection.

The original presentation compares SSL and TLS and identifies SSL as the predecessor to TLS. The project focuses on TLS for protecting email in transit.

### 2.2 End-to-end encryption

End-to-end encryption (E2EE) protects message content so that it is intended to be readable only by the communicating parties. The project explains the public/private key model:

- A **public key** can be shared with other people so that they can encrypt messages for its owner.
- A **private key** is kept secret by its owner and is used for decryption and for creating digital signatures.

The presentation discusses S/MIME, OpenPGP/PGP, and Bitmessage as end-to-end encryption approaches.

#### S/MIME

S/MIME (Secure/Multipurpose Internet Mail Extensions) uses certificates and asymmetric cryptography. The presentation describes its use for encrypting and digitally signing email. It notes that senders and recipients need compatible certificates and that S/MIME is commonly used in organizational environments.

#### PGP, OpenPGP, and GPG

The project discusses PGP (Pretty Good Privacy), OpenPGP, and GPG (GNU Privacy Guard). It describes PGP as combining symmetric and asymmetric cryptography:

1. The message is encrypted using a symmetric session key.
2. The session key is encrypted using the recipient's public key.
3. The recipient uses their private key to recover the session key and decrypt the message.

The presentation also discusses digital signatures and public-key sharing as ways to support authenticity and integrity. It relates these properties to the CIA triad: confidentiality, integrity, and availability.

#### Bitmessage

The source describes Bitmessage as a peer-to-peer encrypted messaging protocol that does not depend on central servers or certificate authorities. It uses public/private keys, encrypts messages for intended recipients, and requires a compatible Bitmessage client.

### 2.3 Email providers and client options discussed

The presentation names ProtonMail, Tutanota, and Hushmail as encrypted email provider examples. It also discusses encryption options and limitations associated with Outlook, Gmail, and Apple Mail, including S/MIME and third-party tools such as FlowCrypt and Virtru.

It notes that Gmail Confidential Mode is not the same as end-to-end encryption. The project chooses FlowCrypt as the practical PGP demonstration tool.

These are examples recorded in the source presentation, not a current comparison of product features, prices, or subscription plans. Check each provider's current documentation before selecting a service.

## 3. Practical PGP encryption with FlowCrypt

The project demonstrates PGP-based email encryption using FlowCrypt with two Gmail test accounts. The original presentation assigns the participants the names **Zeus** (sender) and **Xannon** (recipient). Their email addresses are omitted from this public version.

### 3.1 Setup described in the project

1. Open Mozilla Firefox.
2. Find the FlowCrypt browser extension.
3. Install the extension and grant the requested browser permissions.
4. Use the browser's extension menu to pin FlowCrypt to the toolbar, if desired.
5. Open FlowCrypt and sign in to the Gmail account used for the demonstration.
6. Create a strong private key.
7. Store the private key safely, preferably in encrypted storage. Do not share the private key.
8. Repeat the setup for the recipient account. The presentation notes that both Gmail accounts need FlowCrypt to send and receive the demonstrated encrypted messages.

### 3.2 Public-key exchange and encrypted message flow

The demonstration then follows this sequence:

1. Open the recipient's Gmail account and use FlowCrypt's additional settings to download the recipient's public key.
2. Save the public-key file.
3. Return to the sender's account and add the recipient as a contact.
4. Import the saved recipient public key into the sender's FlowCrypt contact/key list.
5. Select the recipient and compose a test message using the PGP encryption option.
6. Send the encrypted message.
7. Open the recipient's account and verify that the recipient can decrypt and read the message.
8. Send an encrypted acknowledgement from the recipient back to the sender.

The original presentation includes screenshots showing the test accounts, public-key download and import, an encrypted test message, a comparison of encrypted and unencrypted email, and the recipient's acknowledgement. It also notes that a mobile device without FlowCrypt integration could not display the same integration experience.

**Key handling reminder:** Share public keys as required for encryption. Keep private keys secret and securely stored.

## 4. Email account security and authentication

The project recommends reviewing the security settings of email accounts such as Gmail and Outlook.

### 4.1 Account-security checklist

- Use a strong, unique password and a reputable password manager.
- Enable two-factor authentication (2FA) or multi-factor authentication (MFA).
- Consider an authenticator application; the presentation names Google Authenticator and Authy as examples.
- Review account activity and login history.
- Sign out unknown or inactive sessions.
- Review connected applications and services.
- Remove apps and services that no longer need access to the account.

The source explains that MFA adds another verification step beyond a password. It lists account takeover, identity theft, financial loss, data exposure, and reputational damage among the risks of relying on a password alone.

### 4.2 SPF, DKIM, and DMARC

The project describes three domain-based email authentication mechanisms:

- **SPF:** Identifies the IP addresses authorized to send email for a domain. A receiving server can check whether a message came from an authorized sending host.
- **DKIM:** Uses a cryptographic signature associated with a sending domain. The receiving system can use the published public key to validate the signature and check whether signed message content has been altered.
- **DMARC:** Builds on SPF and DKIM. It allows a domain owner to publish how receiving systems should handle messages that fail authentication checks, and it supports reporting about authentication results.

The presentation explains that SPF, DKIM, and DMARC records are published in DNS as TXT records. Together, these mechanisms help reduce domain spoofing and improve the handling of messages that fail authentication.

> **Source terminology note:** The original PDF expands SPF as “Secure Policy Framework.” This README retains the acronym SPF without repeating that expansion; verify terminology against an authoritative standard before using the original slide wording in other material.

## 5. Authenticating emails

The project demonstrates checking an email's authentication results in Gmail.

### 5.1 Checking an email in Gmail

1. Open the email in Gmail using a web browser.
2. Open the message's three-dot **More** menu.
3. Select **Show original**.
4. In the original-message view, locate the SPF, DKIM, and DMARC results.
5. Review whether each result is reported as `PASS` or `FAIL`.

The presentation describes the following interpretations:

- `SPF=PASS`: The SPF check passed.
- `DKIM=PASS`: The DKIM signature check passed.
- `DMARC=PASS`: The DMARC check passed.
- An SPF failure may indicate a DNS configuration problem or a message sent from an unauthorized source.
- A DKIM failure may indicate a signature-validation problem.
- A DMARC failure may be associated with DNS, SPF, DKIM, or policy-alignment problems.

### 5.2 Example investigation recorded in the project

The source presentation shows an example where SPF failed while DKIM and DMARC passed for a domain that was examined. It then describes using DNS lookup and email-authentication checking services to investigate the SPF result. The source records an SPF-related IP-address mismatch and lists these items for attention:

1. SPF record update.
2. DMARC policy update.
3. SOA expire value.

The presentation suggests reviewing DNS TXT records, starting with a monitoring-oriented SPF ending such as `~all` before considering `-all`, and reviewing DMARC policy progression from `p=none` to `p=quarantine` and then `p=reject` after legitimate senders have been checked. It also cites an SOA expire range of 14–28 days.

These settings are presented as findings and suggestions in the source project, not as universal DNS settings. DNS changes can affect legitimate mail delivery and should be made only after reviewing the domain's actual sending services and authoritative provider guidance. The source specifically cautions against enforcing quarantine or rejection before checking for legitimate senders that could be affected.

## 6. Integrity and tamper-proofing

The project uses digital signatures and hashing to discuss message authenticity and file integrity.

- **Digital signatures** are described as a feature of PGP and S/MIME that can help verify the sender and whether signed content has been altered.
- **Hashing** creates a fixed-size fingerprint of a file or data. A change to the file produces a different hash value.

The project demonstrates checking the integrity of an attachment rather than hashing the entire email.

### 6.1 Generate a SHA-256 hash

**Windows PowerShell:**

```powershell
Get-FileHash .\abc.txt -Algorithm SHA256
```

**Linux:**

```bash
shasum -a 256 abc.txt
```

The PowerShell command above formats the algorithm name as `SHA256`; the original PDF displays it with a space as `SHA 256`.

### 6.2 Attachment-integrity demonstration

The presentation describes this example:

1. The sender, Zeus, generates a SHA-256 hash for a file named `SecretFile.txt`.
2. Zeus encrypts the file using FlowCrypt and sends it to Xannon as an attachment.
3. Zeus sends the hash separately so the recipient can compare it independently.
4. Xannon downloads and decrypts the attachment.
5. Xannon generates a SHA-256 hash of the received file.
6. Xannon compares the new hash with the hash provided by Zeus. Matching values indicate that the file contents match the file used to generate the original hash.

The source also suggests using a virtual machine for the recipient-side download/checking exercise, and mentions scanning attachments with VirusTotal as an additional check. It notes that password-protecting a ZIP archive could be an additional measure.

## 7. Secure email gateways and filtering

### 7.1 Secure email gateways

A Secure Email Gateway (SEG) is described as a checkpoint for incoming and outgoing email. A gateway can inspect messages for spam, malware, phishing, and possible data leaks. The presentation discusses content analysis, automated or manual filters, sandboxing, encryption, and data loss prevention.

The benefits listed in the project include:

- Improved email security and threat detection.
- Reduced spam and unwanted messages.
- Prevention of some data leaks through filtering and DLP controls.
- Support for organizational security policies and regulatory requirements.
- Reduced operational impact from email-borne attacks.
- Protection of an organization's email reputation.

The source discusses cloud-based and on-premises gateways, as well as integrations with cloud email providers.

### 7.2 AI-assisted email threat detection

The presentation names Google Workspace, Microsoft Defender for Office 365, Barracuda Email Protection, TitanHQ, and Darktrace as examples of products or services associated with email threat detection. It also mentions SpamAssassin and TensorFlow in the context of open-source or custom filtering approaches.

The project notes that some enterprise features may require paid plans, technical expertise, or additional setup. These names are included as examples from the source presentation and are not an endorsement or a current product comparison.

### 7.3 Manual Gmail filters

The project demonstrates using Gmail filters to block, delete, or sort selected messages. The steps described are:

1. Open Gmail quick settings.
2. Select **See all settings**.
3. Open **Filters and Blocked Addresses**.
4. Select **Create a new filter**.
5. Enter the criteria that should match a message.
6. Choose the action to apply to matching messages and save the filter.

The source lists these filter criteria:

- **From:** Match particular sender addresses or domains.
- **To:** Match messages sent to a particular address.
- **Subject:** Match subject-line words or phrases.
- **Has the words:** Match text in the message.
- **Doesn't have:** Exclude messages containing specified words.
- **Has attachment:** Match messages with attachments.
- **Size:** Match messages by size.

The presentation includes screenshots showing the filter creation and a test of the resulting rule.

### 7.4 Data Loss Prevention (DLP)

The project describes DLP as a set of controls that inspect message content, attachments, and metadata for sensitive information such as personally identifiable information (PII). Depending on configured policies, a DLP system may block, quarantine, encrypt, or alert on a message.

The source notes that DLP can be implemented at email gateways, servers, clients, and cloud platforms. More advanced policies may use data classification and context to reduce false positives. It also distinguishes basic protections available in standard email clients from comprehensive DLP policies generally implemented in organizational environments.

The presentation names Barracuda Email Security Gateway as a commercial gateway example. It lists SpamAssassin, ClamAV, SPF, DKIM, DMARC, GPG/FlowCrypt, and built-in email-provider security features among free or open-source tools and strategies.

## 8. User training and awareness

The project treats informed and vigilant users as an important part of email security.

### 8.1 Training topics

- Recognizing deceptive senders, suspicious links, and unsafe attachments.
- Reviewing suspicious messages for signs of phishing or other malicious activity.
- Using strong, unique passwords and password managers.
- Enabling MFA with an authenticator application.
- Keeping email clients, operating systems, and antivirus software updated.
- Handling sensitive data carefully.
- Following security guidelines and reporting suspicious messages to IT or the responsible support team.

The presentation suggests webinars, interactive workshops, phishing simulations, and professional training platforms such as KnowBe4 and Cybrary.

### 8.2 Ongoing awareness

The source recommends regular simulated phishing exercises, security reminders, newsletters or posters, quizzes, periodic reviews of security settings, monitoring for unusual account activity, and keeping users informed about new threats. It names KnowBe4 and Mimecast in connection with automated awareness campaigns and learning modules.

### 8.3 Expected impact

The benefits described include better threat recognition and reporting, reduced exposure to email-based attacks, and a stronger security-conscious culture.

## 9. Policy, compliance, and Zero Trust

### 9.1 Privacy and security frameworks discussed

The presentation references the following laws, regulations, and standards:

- **GDPR:** Discussed in relation to protection of personal data of EU residents, including encryption, access restrictions, and privacy principles.
- **CCPA / CPRA:** Discussed in relation to California residents' rights concerning personal information.
- **HIPAA:** Discussed in relation to protected health information and safeguards such as encryption, access controls, and audit trails.
- **ISO 27001, PCI DSS, and SOC 2:** Mentioned in the sample organizational policy material.

These are topics covered by the source document, not a claim that this personal project or its environment has been audited, certified, or found compliant. Applicability depends on the organization, data, jurisdiction, and actual implementation.

### 9.2 Sample organizational email policies

The presentation includes policy examples framed around a global consulting firm. They are documented as examples, not as policies adopted or certified by the project author.

**Email encryption policy**

- Protect sensitive information transmitted by email.
- Encrypt email containing PII, financial, healthcare, or confidential business information.
- Use approved encryption solutions such as PGP, S/MIME, or an organization's secure email system.

**Email authentication policy**

- Verify email legitimacy and reduce spoofing and phishing.
- Use SPF and DKIM for sender verification and message-signature checks.
- Use DMARC to define handling of authentication failures.
- Require MFA for employee email accounts, particularly accounts handling sensitive information.
- Review the security posture of third-party vendors.

**Incident response policy**

The sample policy describes monitoring and reporting suspicious messages within 24 hours, categorizing incidents by severity, and quarantining messages or isolating affected systems. It states that affected users should be notified within 48 hours, followed by forensic analysis, malware removal, account protection, recovery, and a post-incident review. These response times are part of the example policy in the source presentation, not a measured service level for this project.

**Data loss prevention policy**

- Use rules and filters to identify and prevent sensitive information from leaving the organization through email.
- Integrate anti-malware and antivirus scanning.
- Maintain regular backups.

**Access controls and audit trails**

- Use role-based access controls and MFA.
- Review access rights periodically.
- Maintain records of email activity, including sender, recipient, date, time, and actions taken.
- Use audit records to investigate security incidents and potential policy violations.

**Vendor management and risk assessment**

- Assess the security controls of third-party providers.
- Review supplier alignment with relevant security requirements.
- Perform periodic risk assessments and update systems and configurations as needed.
- Document security measures and retain assessment and audit records.

**Password policy example**

The sample policy recommends passwords of at least 12 characters, a mixture of character types, no personal information, no reuse, use of a reputable password manager, and storage in trusted encrypted storage. It also mentions changing passwords at least every 90 days. This is reproduced as a source-document policy example, not as a universal or current password-policy standard.

### 9.3 Zero Trust

The project describes Zero Trust Architecture (ZTA) through the principle **“Never Trust, Always Verify.”** It assumes that threats may exist inside or outside a network and that each access request should be authenticated and authorized.

The source highlights:

- Strong identity verification and MFA.
- Least-privilege access.
- Device security assessment and endpoint protection.
- Policy-based access controls.
- Continuous monitoring and threat detection.
- Network segmentation and micro-segmentation.
- Incident response planning and regular review.

The presentation recommends starting with important assets and data flows, strengthening identity and access management, securing devices, training users, and implementing Zero Trust in phases.

## 10. Tools mentioned in the project

The following tools and services are named in the source presentation. Their inclusion indicates that they were discussed in the project; it does not mean every item was installed or deployed.

| Category | Tools and examples listed |
|---|---|
| Network mapping | Nmap, Zenmap |
| Encrypted email providers | ProtonMail, Tutanota |
| Email clients / secure email applications | Thunderbird, Gpg4win |
| S/MIME certificate tools | Actalis, OpenSSL |
| PGP browser extensions | FlowCrypt, Enigmail |
| Virtualization | VirtualBox, VMware |
| Antivirus / anti-malware | ClamAV |
| Online attachment scanning | VirusTotal |
| DNS and email-authentication checks | nslookup.io, `dig`, MXToolbox, DMARC Analyzer |
| Password managers | ProtonPass, Bitwarden, KeePass |
| MFA authenticator | Authy |
| DLP / email gateway examples | TitanHQ, Barracuda Email Security Gateway, Proofpoint, Forcepoint DLP |

## 11. Resources listed in the source presentation

The original presentation lists these websites as learning or product resources:

- [Google](https://www.google.com/)
- [Gmail](https://mail.google.com/)
- [Proton](https://proton.me/)
- [FlowCrypt](https://flowcrypt.com/)
- [Microsoft](https://www.microsoft.com/)
- [Sectigo Store](https://sectigostore.com/)
- [Wikipedia](https://www.wikipedia.org/)
- [ProPrivacy](https://proprivacy.com/)
- [GeeksforGeeks](https://www.geeksforgeeks.org/)
- [Microsoft Copilot](https://copilot.microsoft.com/)
- [Fortinet](https://www.fortinet.com/)
- [Google Gemini](https://gemini.google.com/)

These links are carried over from the source presentation. Product pages, availability, and documentation may change over time.

## 12. Practical work, scope, and limitations

### 12.1 Practical activities described in the source

The original presentation documents or illustrates the following activities:

- Assessment of a home network and router security settings.
- Use of Nmap/Zenmap to identify devices on a local network.
- Review of router authentication, encryption, parental-control, firewall, and DoS-protection settings.
- Configuration of FlowCrypt with Gmail test accounts and exchange of PGP public keys.
- Sending and receiving PGP-encrypted test email.
- Review of Gmail 2FA, login sessions, and connected applications.
- Inspection of SPF, DKIM, and DMARC results in Gmail's **Show original** view.
- Investigation of an SPF failure using DNS lookup and email-authentication tools.
- Generation and comparison of SHA-256 hashes for an encrypted email attachment.
- Creation and testing of Gmail filters.

### 12.2 Topics researched or proposed, not represented as deployed enterprise infrastructure

The presentation also discusses S/MIME, commercial secure email gateways, AI-assisted email filtering, enterprise DLP, regulatory frameworks, organizational incident response policies, and Zero Trust architecture. These subjects provide context and possible controls, but the presentation does not demonstrate that the author deployed a full enterprise email gateway, organization-wide DLP system, or certified compliance program.

### 12.3 Limitations

- The work focuses on a personal Gmail setup and security awareness rather than a custom-built email platform.
- Some advanced security capabilities were excluded due to cost or because free alternatives were preferred.
- Enterprise products are discussed as examples; paid plans and product capabilities should be checked with their providers.
- The source presentation contains screenshots and diagrams that are not reproduced in this text-only Markdown document.
- Security configurations and vendor features can change. Review current provider documentation before applying the steps to a live account or domain.

### 12.4 Public-repository privacy note

The source presentation included example email addresses and local-network details. Those identifiers have not been copied into this public-facing Markdown document. Before publishing any additional screenshots or files, review them for email addresses, account identifiers, network details, login history, connected applications, browser data, or other private information.

## 13. Conclusion

The project concludes that a more secure email environment can combine end-to-end encryption, transport encryption, email filtering, data loss prevention, user training, strong account authentication, attachment hashing, and digital signatures.

Technical controls are important, but they are not sufficient on their own. Users still need to recognize deceptive messages, verify senders, handle attachments carefully, and check file fingerprints when integrity matters. The project emphasizes ongoing awareness and proactive security habits as essential parts of email protection.

---

## Source and attribution

This Markdown document is a structured extraction and reorganization of the project presentation titled *Secure Email Communication System*, attributed on its cover to **M. Hassan Shaikh**. The original presentation contains 114 pages. The PDF itself is intentionally not required by this repository; the project content is documented here.

## License

No license was specified in the source presentation. Add an appropriate repository license before permitting others to reuse, modify, or redistribute this material.
