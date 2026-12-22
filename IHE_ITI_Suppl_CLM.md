**Integrating the Healthcare Enterprise**

![IHE\_LOGO\_for\_tf-docs](media/IHE-logo.jpeg)

**[IHE ITI](https://profiles.ihe.net/ITI)**

**Technical Framework Supplement**

**Certificate Lifecycle Management (CLM)**

**Revision 0.1 – First Draft (not yet reviewed by the Work Group; pre-Public Comment)**

Date: November 24, 2026

Author: IHE ITI Technical Committee

Email: iti@ihe.net

> **Editor notes (delete before publication).**
>
> - Template: IHE Supplement Template Rev 10.6, in Markdown as used by ITI (see ITI.IUA). Diagram sources are PlantUML files in `media/*.puml`; the PNG files in `media/` are rendered from them with `plantuml -tpng media/*.puml`.
> - Transaction numbers `ITI-Y1..Y4` (IHE template placeholders; section numbers `3.Y1..3.Y4`), profile section number `X`, and appendix lettering are placeholders pending DCC assignment.
> - Text marked **[VERIFY]** is a claim from memory or secondary sources that must be checked against the primary source before Public Comment.
> - **[Editorial note: …]** marks drafting comments (for example where a requirement came from). Editorial notes, and every mention of the OR.NET source work outside Appendix A, are removed before publication.
> - Text marked **[WG DECISION]** records a default I chose to make the draft concrete; the Work Group may reverse it. All of these are also listed under Open Issues.
> - This draft is built from: the OR.NET `wg-certificates` draft (AsciiDoc, early/incomplete, contains TODOs), the Certificate Lifecycle Management work item proposal v0.1 (2026-09-15), and the 2026-11-10 ITI F2F slides.

# Foreword

This is a supplement to the IHE IT Infrastructure Technical Framework. Each supplement undergoes a process of public comment and trial implementation before being incorporated into the volumes of the Technical Frameworks.

This supplement is intended for Public Comment. Comments are invited and can be submitted at <https://www.ihe.net/Public_Comment/#IT>. **DO NOT implement this draft.**

This supplement describes changes to the existing technical framework documents. "Boxed" instructions like the sample below indicate to the Volume Editor how to integrate the relevant section(s) into the relevant Technical Framework volume.

> Amend section X.X by the following:

Where the amendment adds text, make the added text **bold underline**. Where the amendment removes text, make the removed text ~~**bold strikethrough**~~. When entire new sections are added, introduce with editor's instructions to "add new text" or similar, which for readability are not bolded or underlined.

General information about IHE can be found at [IHE.net](https://www.ihe.net). Information about the IHE IT Infrastructure domain can be found at [IHE Domains](https://www.ihe.net/ihe_domains/). Information about the organization of IHE Technical Frameworks and Supplements and the process used to create them can be found at [IHE Process](https://www.ihe.net/ihe_process/) and [Profiles](https://profiles.ihe.net). The current version of the IT Infrastructure Technical Framework can be found at <https://profiles.ihe.net/ITI/TF/>.

# CONTENTS

<!-- TOC -->

- [Foreword](#foreword)
- [Introduction to This Supplement](#introduction-to-this-supplement)
- [Open Issues and Questions](#open-issues-and-questions)
- [Closed Issues](#closed-issues)
- [IHE Technical Frameworks General Introduction](#ihe-technical-frameworks-general-introduction)
    - [9 Copyright Licenses](#9-copyright-licenses)
    - [10 Trademark](#10-trademark)
- [IHE Technical Frameworks General Introduction Appendices](#ihe-technical-frameworks-general-introduction-appendices)
    - [Appendix A - Actors](#appendix-a---actors)
    - [Appendix B - Transactions](#appendix-b---transactions)
    - [Appendix D - Glossary](#appendix-d---glossary)
- [Volume 1 - Profiles](#volume-1---profiles)
    - [Domain-specific additions](#domain-specific-additions)
    - [Add new Section X](#add-new-section-x)
- [X Certificate Lifecycle Management (CLM) Profile](#x-certificate-lifecycle-management-clm-profile)
    - [X.1 CLM Actors, Transactions, and Content Modules](#x1-clm-actors-transactions-and-content-modules)
        - [X.1.1 Actor Descriptions and Actor Profile Requirements](#x11-actor-descriptions-and-actor-profile-requirements)
    - [X.2 CLM Actor Options](#x2-clm-actor-options)
        - [X.2.1 One-Time Credential Option](#x21-one-time-credential-option)
        - [X.2.2 Bootstrap Distribution of CA Certificates Option](#x22-bootstrap-distribution-of-ca-certificates-option)
        - [X.2.3 SDC Certificate Content Option](#x23-sdc-certificate-content-option)
    - [X.3 CLM Required Actor Groupings](#x3-clm-required-actor-groupings)
    - [X.4 CLM Overview](#x4-clm-overview)
        - [X.4.1 Concepts](#x41-concepts)
        - [X.4.2 Use Cases](#x42-use-cases)
    - [X.5 CLM Security Considerations](#x5-clm-security-considerations)
    - [X.6 CLM Cross Profile Considerations](#x6-clm-cross-profile-considerations)
    - [Appendices to Volume 1](#appendices-to-volume-1)
        - [Appendix A – Source Concept Mapping, Protocol Comparison, and Gap Analysis (informative)](#appendix-a--source-concept-mapping-protocol-comparison-and-gap-analysis-informative)
- [Volume 2 - Transactions](#volume-2---transactions)
    - [3.Y1 Get CA Certificates [ITI-Y1]](#3y1-get-ca-certificates-iti-y1)
        - [3.Y1.1 Scope](#3y11-scope)
        - [3.Y1.2 Actor Roles](#3y12-actor-roles)
        - [3.Y1.3 Referenced Standards](#3y13-referenced-standards)
        - [3.Y1.4 Messages](#3y14-messages)
        - [3.Y1.5 Protocol Requirements](#3y15-protocol-requirements)
        - [3.Y1.6 Security Considerations](#3y16-security-considerations)
    - [3.Y2 Get CSR Attributes [ITI-Y2]](#3y2-get-csr-attributes-iti-y2)
        - [3.Y2.1 Scope](#3y21-scope)
        - [3.Y2.2 Actor Roles](#3y22-actor-roles)
        - [3.Y2.3 Referenced Standards](#3y23-referenced-standards)
        - [3.Y2.4 Messages](#3y24-messages)
        - [3.Y2.5 Protocol Requirements](#3y25-protocol-requirements)
        - [3.Y2.6 Security Considerations](#3y26-security-considerations)
    - [3.Y3 Enroll Certificate [ITI-Y3]](#3y3-enroll-certificate-iti-y3)
        - [3.Y3.1 Scope](#3y31-scope)
        - [3.Y3.2 Actor Roles](#3y32-actor-roles)
        - [3.Y3.3 Referenced Standards](#3y33-referenced-standards)
        - [3.Y3.4 Messages](#3y34-messages)
        - [3.Y3.5 Protocol Requirements](#3y35-protocol-requirements)
        - [3.Y3.6 Security Considerations](#3y36-security-considerations)
    - [3.Y4 Re-enroll Certificate [ITI-Y4]](#3y4-re-enroll-certificate-iti-y4)
        - [3.Y4.1 Scope](#3y41-scope)
        - [3.Y4.2 Actor Roles](#3y42-actor-roles)
        - [3.Y4.3 Referenced Standards](#3y43-referenced-standards)
        - [3.Y4.4 Messages](#3y44-messages)
        - [3.Y4.5 Protocol Requirements](#3y45-protocol-requirements)
        - [3.Y4.6 Security Considerations](#3y46-security-considerations)
    - [Appendices to Volume 2](#appendices-to-volume-2)
        - [Appendix A – Not applicable](#appendix-a--not-applicable)
        - [Appendix B – Not applicable](#appendix-b--not-applicable)
        - [Namespace Additions for Volume 2](#namespace-additions-for-volume-2)
- [Volume 3 - Content Modules](#volume-3---content-modules)
    - [5 IHE Namespaces, Concept Domains and Vocabularies](#5-ihe-namespaces-concept-domains-and-vocabularies)
        - [5.1 IHE ITI Namespaces](#51-ihe-iti-namespaces)
        - [5.2 IHE ITI Concept Domains](#52-ihe-iti-concept-domains)
        - [5.3 IHE ITI Format Codes and Vocabularies](#53-ihe-iti-format-codes-and-vocabularies)
    - [6 ITI HL7 V3 CDA Content Modules](#6-iti-hl7-v3-cda-content-modules)
    - [7 ITI DICOM Content Definitions](#7-iti-dicom-content-definitions)
    - [Appendices to Volume 3](#appendices-to-volume-3)
- [Volume 4 - National Extensions](#volume-4---national-extensions)
    - [3 National Extensions for <Country Name or IHE Organization>](#3-national-extensions-for-country-name-or-ihe-organization)
        - [3.1 Comments](#31-comments)
        - [3.2 IHE <Country Name> Scope of Changes](#32-ihe-country-name-scope-of-changes)
        - [3.3 CLM Profile](#33-clm-profile)
    - [4 National Extensions for <Country Name or IHE Organization>](#4-national-extensions-for-country-name-or-ihe-organization)
    - [Appendices to Volume 4](#appendices-to-volume-4)

<!-- /TOC -->


# Introduction to This Supplement

This supplement defines the **Certificate Lifecycle Management (CLM) Profile**. CLM lets a device, software-as-a-medical-device (SaMD) component, or infrastructure service obtain, install, and automatically renew the X.509 certificate it needs for Transport Layer Security (TLS), together with the trust anchors required to validate its peers, from any certification authority (CA) that is fronted by a standard enrollment service. In this profile such a device or component is an ATNA Secure Node or Secure Application.

CLM profiles the IETF Enrollment over Secure Transport (EST) protocol (RFC 7030), so that commercial and open-source PKI products that already implement EST can serve healthcare devices without product changes, and so that devices need only one enrollment client implementation across IHE domains. Certificate content that is specific to a domain, for example Extended Key Usages (EKUs) and subject alternative name (SAN) structure, is defined by options in that domain's profiles and is conveyed through the standard EST CSR-attributes mechanism.

CLM complements ATNA: ATNA requires Secure Nodes to authenticate with X.509 certificates but does not say how they obtain them (ITI TF-2: 3.19.6.5).

This supplement adds:

- Volume 1: new Section X (CLM Profile), with an Appendix A of candidate background material (mapping of source concepts, protocol comparison, ISO 17090 and IHE-RO RTSEC synergy/gap analysis).
- Volume 2: four new transactions, Get CA Certificates [ITI-Y1], Get CSR Attributes [ITI-Y2], Enroll Certificate [ITI-Y3], Re-enroll Certificate [ITI-Y4].
- General Introduction Appendices A, B, D: one new actor (Enrollment Service), four transactions, glossary terms. The Secure Node and Secure Application actors are reused from ATNA.

# Open Issues and Questions

| # | Issue | Default taken in this draft |
|---|-------|-----------------------------|
| OI-1 | **Profile name/acronym.** The first draft was named DCE (Device Certificate Enrollment). The RTSEC and OR.NET groups have since agreed on CLM, because it covers both software systems and devices throughout their certificate lifecycle. Does the scope need to be extended to match the name? | **CLM – Certificate Lifecycle Management**. The transactions in this draft cover enrollment and renewal; revocation and operator functions are only partly covered, see OI-6 and OI-7. Uniqueness of the acronym across IHE domains has not been checked. |
| OI-2 | **Protocol choice.** EST is the only protocol normatively profiled. ACME, lightweight CMP (RFC 9483), SCEP and BRSKI are compared in Appendix A.2 but not profiled. Is EST the right single base for the PKI vendors (IdenTrust, DigiCert, Keyfactor, Entrust and others)? Which of them support EST `/simplereenroll`, `/csrattrs`, 202-pending and client-certificate authentication? | EST only [WG DECISION]. Vendor support is **[VERIFY]** for every vendor; no vendor claims are made. A PKI-vendor outreach is needed (F2F: “PKI manufacturers are not members of IHE – how do we bring them on board?”); see also OI-20. |
| OI-3 | **Re-enrollment vs. OR.NET.** The OR.NET draft (R14) states `simplereenroll` is *not used*. The work item requires unattended renewal. | CLM profiles `/simplereenroll` as required for renewal. This is a conflict to resolve with OR.NET. |
| OI-4 | **Healthcare-specific conventions in the source work.** The source work (OR.NET) defines (a) an *Enrollment OID*: a special identifier placed in the Extended Key Usage (EKU) field of a manufacturer-issued device identity certificate, so that the enrollment service can recognize it as an enrollment certificate; and (b) a cryptographically *signed trusted certificate bundle*: a signed package used to distribute the trust anchors instead of, or in addition to, the standard EST `/cacerts` operation. Commodity EST servers are not known to support either. | Neither is in CLM. Both are SDC-specific and remain open items in the separate SDPi extension supplement (`../DCE_SDPi_Extension/`). CLM obtains equivalent behavior from standard mechanisms: client-certificate authentication against a configured issuer, and `/cacerts`. **[Editorial note: gap recorded in A.1.]** |
| OI-5 | **ATNA.** CLM reuses the ATNA Secure Node and Secure Application actors. ATNA expects those actors to record audit events (ITI-20). Does claiming CLM require conformance to the ATNA profile as a whole, including auditing, or only the CLM transactions? (F2F: “Is ATNA suitable as a base for all IHE domains?”; IHE-DEV (SDPi issue 362), IHE-RAD and IHE-RO question required auditing.) | X.3 holds placeholder text with `<should / shall – TBD>`; audit triggers are OI-19 [WG DECISION]. Until decided, a CLM Secure Node is not required to implement ITI-20. |
| OI-6 | **Revocation and incident handling.** The proposal lists revocation workflow and relying-party revocation profiles (CRL, delta CRL, OCSP). EST has no revocation operation. | Out of the CLM transactions. **ATNA review (ITI TF-1: 9; ITI TF-2: 3.19 and 3.20):** ATNA contains no requirement or option for checking certificate revocation (CRL or OCSP), so there is currently no link between the two profiles on this topic. ITI-19 requires validation either by chain to a trusted CA or by direct comparison (3.19.6.1) and states that how certificates are obtained is not specified (3.19.6.5). The “User authentication revocation” item in the ITI-20 audit event list concerns user accounts, not certificates. Options: (a) leave to local policy; (b) a CP to ATNA ITI-19 adding revocation-status checking; (c) an option here or in a sibling profile for revocation-status distribution (CRL, OCSP). X.5 gives guidance only. |
| OI-7 | **Operator (PKI administrator) functions.** Revocation management, RA configuration, audit, archive, dashboards. | Out of scope; PKI internals are explicitly outside the profile (F2F slide "Keep the work item bounded"). A *capability checklist* for Enrollment Services is in X.4.1.6 (informative). |
| OI-8 | **Device identity.** A PKI that issues device certificates needs a stable, unique device identifier that it can authorize and place in the certificate. How is that identity (for example serial number or software instance ID) established, authenticated and represented? Identity tied to a replaceable physical component is discussed in X.4.1.7. | CLM requires only that the Enrollment Service authenticates an initial credential (a device identity certificate per IEEE 802.1AR IDevID, or a one-time credential) and that the identity in the CSR matches the authenticated identity; the identifier format is not defined here. SDC-specific identity content (UDI-derived identifiers) is expected to be defined by an SDPi option (the SDC Certificate Content Option, X.2.3, placeholder). |
| OI-9 | **Authorization model.** The source work offers a pre-registered allow-list (zero touch), manual approval, and a one-time password. Which are baseline and which are options? | Allow-list and approval (HTTP 202) are baseline Enrollment Service behavior (X.1.1.2); the One-Time Credential Option is the only option for this decision (X.2.1), kept for security reasons. |
| OI-10 | **Trust-anchor bootstrap.** EST `/cacerts` can be requested over a TLS connection the device cannot yet authenticate, which is unauthenticated on first use (RFC 7030 §4.1.1). | Baseline: the Secure Node can authenticate the Enrollment Service's TLS certificate from a trust anchor configured before first use. The unauthenticated first-use method is added as an **option** (Bootstrap Distribution of CA Certificates Option, X.2.2), not standard behavior. RFC 7030 §4.1.1 still requires an authorized user to verify the CA certificate against out-of-band data such as a fingerprint. Offline/headless provisioning of trust anchors is not specified. |
| OI-11 | **Crypto agility and PQC.** The proposal asks for crypto agility with PQC "on the horizon". | CLM is algorithm-neutral; algorithms are set by the certificate profile. Whether EST/PKCS#10 can carry PQC keys and signatures **[VERIFY – IETF LAMPS work]** is open. |
| OI-12 | **ISO 17090 and IHE-RO RTSEC.** Alignment not yet assessed from primary sources. | Preliminary tables in A.3 and A.4 with explicit gaps. A.4 is a placeholder: no RTSEC text was available to the editor. |
| OI-13 | **Digital signature use cases.** The kickoff list included electronic-signature use cases. | Out of scope; CLM addresses TLS/device authentication certificates. Signature certificates are an ISO 17090 theme (A.3). |
| OI-14 | **Minimum certificate content.** Should this profile state minimum content requirements for issued certificates (keyUsage, EKU serverAuth/clientAuth, SAN types), or leave content wholly to domain options? | A minimal baseline is in X.1.1.2 (requirement 7) and X.4.1.4; domain options may refine it. |
| OI-15 | **Validity period.** ATNA ITI-19 recommends a maximum certificate lifetime of 2 years **[VERIFY wording]**. With automated renewal much shorter lifetimes become feasible. | CLM sets no maximum; certificate profile does. |
| OI-17 | **Ad-hoc (direct-trust) profile.** The source work defines an “ad-hoc profile” for small installations (manufacturer-issued certificates, manually installed trust anchors, per-device allow-lists, no central service). Note the **terminology collision** with WS-Discovery “ad hoc” *discovery* mode in SDPi. ATNA ITI-19 (3.19.6.1.2) already permits direct certificate validation. | **Open item.** Not part of CLM (its answer for “no PKI” is an off-the-shelf EST service, Use Case 4). Carried as an open item in the SDPi extension, which is the only place it could live because it is SDC-specific. Decision needed: drop, or define there as an alternative to CLM. |
| OI-18 | **`/csrattrs` is the extension point for domain certificate content but is a weak spot.** RFC 7030's CSR-attributes encoding was ambiguous (corrected by RFC 8951 §4 and further clarified by the IETF LAMPS work published as **RFC 9908** (Proposed Standard, January 2026; updates RFC 7030 and RFC 9148, per the RFC Editor page)); server support varies, e.g. DigiCert documents `/csrattrs` for Device Trust Manager but it was not confirmed for Trust Lifecycle Manager (A.2). | CLM requires RFC 8951 and RFC 9908 behaviour for ITI-Y2, which is optional. If many CAs lack `/csrattrs`, domain options must also publish their certificate content in documentation/CA templates. |
| OI-19 | **ATNA audit triggers.** If actors are grouped with ATNA (X.3), which ATNA audit events apply? Candidates: *Application Activity* (start/stop of the enrollment client or service), *Security Alert* (failed authentication, rejected CSR, unknown identity, expired credential), and others such as *Node Authentication Failure*, *Network Entry*, *Audit Log Used*, and administrator actions on the approved-identity list. Which are mandatory, which optional, and are new event type codes needed? (F2F: IHE-DEV/RAD/RO question required auditing; SDPi issue 362.) Checked against DICOM PS3.15 Annex A.5: *Application Activity* (A.5.3.1, EventID 110100, application start/stop) and *Security Alert* (A.5.3.11, EventID 110113, e.g. node authentication failure) exist as defined messages; *Network Entry* and *Audit Log Used* could not be confirmed and *User Authentication* appears only as an example EventID. **[VERIFY the remaining names in the current PS3.15 A.5.3 index]** | Placeholder grouping text only; no event is required yet. Ask the ITI and DEV/RO/RAD groups. |
| OI-20 | **Who claims the Enrollment Service actor?** PKI vendors (IdenTrust, DigiCert, Keyfactor, Entrust) are not IHE members. The Enrollment Service requirements apply to the EST interface of a vendor's product, or of a gateway that a hospital or integrator runs in front of its CA. | The actor is kept; CA/RA internals are out of scope (Figure X.4.1-1). How the actor is claimed (vendor or integrator Integration Statement) is to be decided with the vendor outreach in OI-2. |
| OI-21 | **TLS requirement by reference.** CLM states its TLS requirement by reference to the ATNA option “STX: TLS 1.3 Default with TLS 1.2 Fallback” proposed in CP-ITI-1332 (BCP 195), without requiring the Enrollment Service to be an ATNA actor. The section number (ITI TF-2: 3.19.6.2.x) is a placeholder. | Depends on the outcome and numbering of CP-ITI-1332. |
| OI-22 | **Named options.** IHE minimizes options. Current options: One-Time Credential (X.2.1, security), Bootstrap Distribution of CA Certificates (X.2.2, an RFC 7030 choice), and the SDC Certificate Content Option (X.2.3), a placeholder that points to an SDPi option in the way ATNA's Radiology Audit Trail Option points to RAD TF-3. | Confirm each, or fold into baseline. |

# Closed Issues

None.

# IHE Technical Frameworks General Introduction

The IHE Technical Frameworks General Introduction is shared by all of the IHE domain technical frameworks. Each technical framework volume contains links to this document where appropriate.

## 9 Copyright Licenses

IHE technical documents refer to, and make use of, a number of standards developed and published by several standards development organizations. Please refer to the IHE Technical Frameworks General Introduction, Section 9 – Copyright Licenses for copyright license information for frequently referenced base standards. Information pertaining to the use of IHE International copyrighted materials is available there. *(Retain template boilerplate in the final.)*

## 10 Trademark

IHE® and the IHE logo are trademarks of the Healthcare Information Management Systems Society in the United States and trademarks of IHE Europe in the European Community. Please refer to the IHE Technical Frameworks General Introduction, Section 10 – Trademark for information on their use.

# IHE Technical Frameworks General Introduction Appendices

Update the following appendices to the General Introduction as indicated below. These are not appendices to the ITI Technical Framework volumes but to the IHE Technical Frameworks General Introduction located at <https://profiles.ihe.net/GeneralIntro/>.

> **NOTE:** All new actors, transactions and glossary terms require DCC approval before a Trial Implementation supplement is published.

## Appendix A - Actors

Add the following actors to the IHE Technical Frameworks General Introduction Appendix A:

| Actor Name | Definition |
|------------|------------|
| Enrollment Service | An actor that exposes the CLM (EST) interface to Secure Nodes and Secure Applications. It acts as the registration authority (RA): it authenticates and authorizes enrollment requests and obtains certificate issuance from a certification authority (CA), which it may operate itself or reach through a vendor interface. |

The Secure Node and Secure Application actors are defined by ATNA and are reused unchanged; CLM adds transactions to them.

## Appendix B - Transactions

Add the following transactions to the IHE Technical Frameworks General Introduction Appendix B:

| Transaction | Definition |
|-------------|------------|
| Get CA Certificates [ITI-Y1] | A Secure Node retrieves the CA certificates (trust anchors and intermediates) from an Enrollment Service. |
| Get CSR Attributes [ITI-Y2] | A Secure Node retrieves the attributes it is expected to include in a certificate signing request. |
| Enroll Certificate [ITI-Y3] | A Secure Node submits a certificate signing request and receives an operational certificate. |
| Re-enroll Certificate [ITI-Y4] | A Secure Node renews or re-keys an existing certificate by authenticating with that certificate. |

## Appendix D - Glossary

Add the following new glossary terms to the IHE Technical Frameworks General Introduction Appendix D:

| Term | Definition | Synonyms | Acronym |
|------|------------|----------|---------|
| Certificate Revocation List | A signed list, published by a CA, of certificates that are no longer to be trusted before their expiry. | | CRL |
| Certificate Signing Request | A message from a Secure Node containing its public key and requested attributes, signed with the corresponding private key (PKCS#10, RFC 2986). | | CSR |
| Certification Authority | A service that issues and signs X.509 certificates and vouches for the identity bound to the public key in each. | | CA |
| Device Identity Certificate | A certificate installed at manufacture or by a service process that identifies a device by a manufacturer-assigned unique identifier and is used to authenticate it for initial enrollment (IEEE 802.1AR IDevID). | IDevID | |
| Enrollment | The process by which a Secure Node obtains its first operational certificate. | Initial enrollment | |
| Enrollment over Secure Transport | An IETF protocol (RFC 7030) by which a client obtains certificates and CA certificates from a certification authority over HTTPS. | | EST |
| Extended Key Usage | An X.509 certificate extension that lists the purposes for which the certificate may be used, for example TLS server authentication or TLS client authentication. | | EKU |
| Initial Credential | A credential, other than the operational certificate, used to authenticate a Secure Node to an Enrollment Service for initial enrollment: a device identity certificate or a one-time credential. | | |
| Mutual TLS | TLS in which both the server and the client authenticate with X.509 certificates. | Client-certificate authentication | |
| Online Certificate Status Protocol | A protocol by which a relying party asks a CA, in real time, whether a certificate has been revoked. | | OCSP |
| Operational Certificate | The certificate issued by the Enrollment Service that a Secure Node uses for secure communication with peers. | LDevID (IEEE 802.1AR) | |
| Public Key Infrastructure | The combination of CAs, RAs, policies and software used to issue, distribute, validate and revoke X.509 certificates. | | PKI |
| Re-enrollment | The process by which a Secure Node replaces an unexpired or recently expired operational certificate, authenticating with that certificate. | Renewal | |
| Registration Authority | A service that authenticates and authorizes certificate requests on behalf of a CA, which then issues the certificate. | | RA |
| Subject Alternative Name | An X.509 certificate extension that carries identities of the certificate holder, such as a DNS name, IP address or URI. | | SAN |
| Transport Layer Security | The IETF protocol that provides authenticated, encrypted connections. | | TLS |
| Trust Anchor | A CA certificate that a Secure Node trusts as the root of a certification path. | | |
| X.509 Certificate | A digital document, signed by a CA, that binds a public key to an identity (RFC 5280). | | |

> **[Editorial note: terms already defined in the IHE General Introduction glossary are dropped by the volume editor. Several of these terms are added to help reviewers who are not PKI specialists.]**

---

# Volume 1 - Profiles

## Domain-specific additions

None.

## Add new Section X

> Reserve a section number in ITI TF-1 and replace "X" throughout.

# X Certificate Lifecycle Management (CLM) Profile

The Certificate Lifecycle Management (CLM) Profile lets a Secure Node (or Secure Application) obtain and automatically maintain the certificate it needs for TLS from the organization's PKI, without manually transferring certificate signing requests or hand-installing certificates and trust anchors. An installer supplies the Secure Node with the address of the enrollment service and a way to authenticate itself; the Secure Node then generates its own key, requests its certificate over the network, installs the CA trust anchors, and renews before expiry without downtime.

CLM is a **transport/workflow profile** (it defines transactions between two actors; it defines no content module).

CLM does not define a new PKI protocol. It selects and constrains the IETF EST protocol (RFC 7030), which commercial PKI products implement, and it leaves CA internals, revocation infrastructure and clinical certificate policy to their owners.

CLM reuses the Secure Node and Secure Application actors of the ATNA Profile as the device actors. In this profile, “Secure Node” means a Secure Node or a Secure Application.

## X.1 CLM Actors, Transactions, and Content Modules

General definitions of actors are given in the Technical Frameworks General Introduction Appendix A. IHE Transactions are in Appendix B. Both appendices are at <https://profiles.ihe.net/GeneralIntro/index.html>.

Figure X.1-1 shows the actors directly involved in the CLM Profile and the transactions between them.

![Figure X.1-1: CLM Actor Diagram](media/fig-X.1-1-actors.png)

**Figure X.1-1: CLM Actor Diagram**

Table X.1-1 lists the transactions for each actor directly involved in the CLM Profile. To claim compliance with this profile, an actor shall support all required transactions (labeled "R") and may support the optional transactions (labeled "O").

**Table X.1-1: CLM Profile – Actors and Transactions**

| Actors | Transactions | Initiator or Responder | Optionality | Reference |
|--------|--------------|------------------------|-------------|-----------|
| Secure Node / Secure Application | Get CA Certificates [ITI-Y1] | Initiator | R | ITI TF-2: 3.Y1 |
| | Get CSR Attributes [ITI-Y2] | Initiator | O | ITI TF-2: 3.Y2 |
| | Enroll Certificate [ITI-Y3] | Initiator | R | ITI TF-2: 3.Y3 |
| | Re-enroll Certificate [ITI-Y4] | Initiator | R | ITI TF-2: 3.Y4 |
| Enrollment Service | Get CA Certificates [ITI-Y1] | Responder | R | ITI TF-2: 3.Y1 |
| | Get CSR Attributes [ITI-Y2] | Responder | O | ITI TF-2: 3.Y2 |
| | Enroll Certificate [ITI-Y3] | Responder | R | ITI TF-2: 3.Y3 |
| | Re-enroll Certificate [ITI-Y4] | Responder | R | ITI TF-2: 3.Y4 |

> RFC 7030 treats `/csrattrs` as optional for servers; therefore ITI-Y2 is optional for both actors. Secure Nodes shall tolerate a server that does not support it (HTTP 404/501).

### X.1.1 Actor Descriptions and Actor Profile Requirements

Most requirements are documented in the transactions (Volume 2). This section documents additional requirements on the actors.

#### X.1.1.1 Secure Node / Secure Application

The Secure Node is the device, software component or service that needs a certificate. It generates and protects its own key pair, so the private key never leaves it.

Requirements:

1. The Secure Node shall generate its key pair locally and shall not export the private key.
2. The Secure Node shall be configurable with the Enrollment Service URI (including the optional EST label) by an authorized user or provisioning process.
3. The Secure Node shall authenticate the Enrollment Service's TLS certificate against a trust anchor configured before first use (RFC 7030 §3.3.1, §4.1.2), and shall verify the CA certificates it obtains before relying on them. A Secure Node that supports the Bootstrap Distribution of CA Certificates Option (X.2.2) may instead follow that option.
4. The Secure Node shall authenticate to the Enrollment Service for initial enrollment with its device identity certificate (TLS client certificate). A Secure Node that holds no device identity certificate shall support the One-Time Credential Option (X.2.1).
5. The Secure Node shall honor an HTTP 202 response with `Retry-After` (RFC 7030 §4.2.3) by repeating the request after the indicated period, up to a configurable maximum.
6. The Secure Node shall initiate re-enrollment without operator action when the remaining validity of its operational certificate falls below a configurable threshold, and shall retry with back-off on failure (Section X.4.2.3).
7. The Secure Node shall periodically refresh CA certificates (ITI-Y1) and update its trust store without interrupting communication.
8. The Secure Node shall expose to an authorized administrator the identity, validity and issuer of its operational certificate and the list of installed trust anchors (supports operator audit).
9. When the operational certificate expires or enrollment fails repeatedly, the Secure Node shall alert an administrator by a mechanism of its choice. It is not a CLM requirement that normal operation continue.
10. The Secure Node shall use TLS as specified in ITI TF-2: 3.19.6.2.x (STX: TLS 1.3 Default with TLS 1.2 Fallback Option), which applies BCP 195, and shall not use TLS early data (0-RTT). **[Editorial note: section number is a placeholder from CP-ITI-1332; see OI-21.]**

#### X.1.1.2 Enrollment Service

The Enrollment Service is the device-facing front of the organization's PKI. The Enrollment Service is a requirement on the EST interface only: how it reaches the CA, and any further RA back-office functions, are out of scope. A PKI vendor's EST endpoint, or a gateway that an organization runs in front of its CA, can claim this actor (see OI-20).

Requirements:

1. The Enrollment Service shall implement the server requirements of RFC 7030 for the `cacerts`, `simpleenroll` and `simplereenroll` operations.
2. The Enrollment Service shall authenticate every enrollment request and shall apply an authorization decision before issuing. For authentication by device identity certificate (TLS client certificate) the Enrollment Service shall:
    - allow the administrator to configure which device-identity issuers (CA certificates) it trusts;
    - authenticate a request only if the client certificate chains to a trusted issuer and is currently valid;
    - issue only if the identity in the client certificate is on the administrator-maintained list of approved identities and the identity in the CSR matches the identity in the client certificate.
3. The Enrollment Service shall issue certificates only in accordance with a configured certificate profile, and shall not issue extensions it does not understand or has not been configured to issue. **[Editorial note: adapted from OR.NET R29.]**
4. The Enrollment Service shall allow an administrator to restrict which identities may enroll and to add or remove them.
5. When a request is authenticated but its identity is not yet on the approved list and is not denied, an Enrollment Service that supports administrator approval shall reply HTTP 202 with `Retry-After` (RFC 7030 §4.2.3), shall list the identity as pending, and shall allow an authorized administrator to approve it. An Enrollment Service that does not support administrator approval rejects unapproved identities. **[Editorial note: corresponds to the OR.NET “device approval flow”, which is optional there.]**
6. The Enrollment Service shall record enrollment events (Section 3.Y3.6).
7. The Enrollment Service shall use TLS as specified in ITI TF-2: 3.19.6.2.x (STX: TLS 1.3 Default with TLS 1.2 Fallback Option), which applies BCP 195, and shall not use TLS early data (0-RTT). **[Editorial note: section number is a placeholder from CP-ITI-1332; see OI-21.]**
8. Unless an option states otherwise, the Enrollment Service shall issue X.509 v3 certificates (RFC 5280) whose keyUsage and extendedKeyUsage permit TLS server and client authentication (`id-kp-serverAuth`, `id-kp-clientAuth`) and that carry the device's identity in subjectAltName (dNSName, iPAddress, uniformResourceIdentifier) and/or subject, using an algorithm acceptable to the Secure Node (OI-11).

## X.2 CLM Actor Options

Options that may be selected for each actor in this profile are listed in Table X.2-1. Dependencies between options, when applicable, are specified in notes.

**Table X.2-1: CLM – Actors and Options**

| Actor | Option Name | Volume and Section |
|-------|-------------|--------------------|
| Secure Node / Secure Application | One-Time Credential | ITI TF-1: X.2.1, ITI TF-2: 3.Y3 |
| | Bootstrap Distribution of CA Certificates | ITI TF-1: X.2.2, ITI TF-2: 3.Y1 |
| | SDC Certificate Content | ITI TF-1: X.2.3, **DEV SDPi: TBD (placeholder)** |
| Enrollment Service | One-Time Credential | ITI TF-1: X.2.1, ITI TF-2: 3.Y3 |
| | SDC Certificate Content | ITI TF-1: X.2.3, **DEV SDPi: TBD (placeholder)** |

> **[Editorial note: IHE minimizes options (OI-22). The One-Time Credential and Bootstrap options exist in RFC 7030. The SDC option follows the pattern of the ATNA Radiology Audit Trail Option, which points to RAD TF-3.]**

### X.2.1 One-Time Credential Option

For Secure Nodes that have no device identity certificate. The administrator creates a single-use credential (for example, a one-time password) bound to the expected identity and certificate profile and conveys it out-of-band to the installer, who enters it on the Secure Node. A Secure Node that supports this option shall present the credential using EST HTTP-based client authentication (RFC 7030 §3.2.3) over TLS. An Enrollment Service that supports this option shall accept it.

The Enrollment Service shall invalidate the credential after one successful issuance and shall expire unused credentials after an administrator-configurable period.

### X.2.2 Bootstrap Distribution of CA Certificates Option

When a Secure Node has no trust anchor with which to authenticate the Enrollment Service, a Secure Node that supports this option may provisionally complete the TLS handshake without authenticating the server, for the purpose of Get CA Certificates [ITI-Y1] only (RFC 7030 §4.1.1). It shall not send HTTP authentication or enrollment requests on that connection. It shall engage an authorized user to verify the returned CA certificate against out-of-band data (for example a SHA-256 fingerprint) before installing it, and it shall not install the certificate if the verification fails.

> **[Editorial note: this is lower assurance than the baseline, which authenticates the server with a trust anchor configured before first use; see OI-10.]**

### X.2.3 SDC Certificate Content Option

The SDC Certificate Content Option defines certificate content requirements for IEEE 11073 SDC devices. A Secure Node that supports this option is grouped with an SDPi SOMDS Provider, SOMDS Consumer or SOMDS Discovery Proxy, and shall request and install a certificate that meets the content requirements of DEV SDPi: **TBD (placeholder; see the SDPi Certificate Management Extension)**. An Enrollment Service that supports this option shall issue certificates with that content when requested.

## X.3 CLM Required Actor Groupings

This profile requires the groupings in Table X.3-1 (placeholder).

**Table X.3-1: CLM – Required Actor Groupings**

| CLM Actor | Actor to be grouped with | Reference | Content Bindings Reference |
|-----------|--------------------------|-----------|----------------------------|
| Secure Node / Secure Application | None (these actors are defined by ATNA; see the audit placeholder below) | – | – |
| Enrollment Service | **<ATNA Secure Node or Secure Application – TBD, OI-5>** | ITI TF-1: 9 | – |

**ATNA audit (placeholder – see OI-5 and OI-19).** A Secure Node that claims CLM and an Enrollment Service **<should / shall – TBD>** record the audit events listed in Table X.3-2 and send them to an Audit Record Repository using the ATNA Record Audit Event transaction [ITI-20]. The TLS requirement of X.1.1.1 and X.1.1.2 is stated by reference and does not require the Enrollment Service to be grouped with an ATNA actor (OI-21).

**Table X.3-2: CLM – Audit triggers (placeholder; applicability to be decided, OI-19)**

| Trigger (ATNA event) | Secure Node | Enrollment Service | Notes |
|----------------------|-------------|--------------------|-------|
| Application Activity (start/stop) | TBD | TBD | |
| Security Alert | TBD | TBD | e.g. authentication or authorization failure, rejected request |
| *Other candidates* | TBD | TBD | to be proposed by the WG |

Other groupings:

- The certificate obtained through CLM is the certificate used for ATNA Authenticate Node [ITI-19].
- Domain actors (for example RO Treatment Delivery Device, RAD Acquisition Modality, DEV SOMDS Provider/Consumer, SDC Discovery Proxy) are grouped with a Secure Node or Secure Application to obtain their TLS certificates. Domain options define such groupings; see X.6.

## X.4 CLM Overview

### X.4.1 Concepts

**Roles and boundary.** A PKI exposes the device-facing Enrollment Service, which is an actor in this profile. CLM standardizes the Secure Node-to-Enrollment Service interaction only. What lies behind the Enrollment Service (the CA and RA back-office) is out of scope.

![Figure X.4.1-1: Roles and profile boundary](media/fig-X.4-1-roles.png)

**Figure X.4.1-1: Roles and profile boundary**

#### X.4.1.1 Credentials and identities

| Credential | Purpose | Lifetime |
|------------|---------|----------|
| Device identity certificate (IDevID) | Authenticates a Secure Node for *initial* enrollment | Typically long; set by manufacturer |
| One-time credential | Authenticates a Secure Node without a device identity certificate | Single use, short |
| Operational certificate (LDevID) | Used for secure communication with peers; authenticates *re-enrollment* | Set by certificate profile |

**Identity** in this document means the cryptographic identity carried by the certificate, not an externally visible marking. A UDI or serial number may be *encoded* in the certificate but is not itself a trusted identity unless it is bound to the key by the certificate. **[Editorial note: from OR.NET R13 and Annex E.]** Manufacturers and administrators should not rely on printed labels alone for authorization decisions.

#### X.4.1.2 Trust anchors

The Secure Node must trust the CA chain that issues its peers' certificates. CLM distributes this via Get CA Certificates. The first retrieval is authenticated by a trust anchor configured before first use or, with the Bootstrap Distribution of CA Certificates Option, is only as trustworthy as the out-of-band check of the anchor (fingerprint, or any equivalent process); subsequent refreshes are authenticated by the already-installed anchors. CA rollover is supported by EST's rollover certificates (RFC 7030 §4.1.3).

#### X.4.1.3 Authorization

Authentication proves *who is asking*; the Enrollment Service must also decide *whether that identity may have a certificate*, and with what content. CLM supports (a) pre-registered identity allow-list, (b) administrator approval of pending identities (202), and (c) one-time credentials.

#### X.4.1.4 Certificate content

CLM does not define certificate content that is specific to a domain; domain-specific options (for example the SDC Certificate Content Option, X.2.3) may do so. In general the operational certificate is an X.509 v3 certificate (RFC 5280) for TLS server and client authentication whose identity is carried in subjectAltName and/or subject. Minimum requirements for issued certificates are stated in X.1.1.2 (requirement 8).

> **[Editorial note: placeholder. Should this profile carry minimum certificate content requirements, or leave all content to domain options? See OI-14.]**

#### X.4.1.5 Relationship to existing protocols

Requirements follow RFC 7030, including `Content-Type: application/pkcs10` requests, `application/pkcs7-mime` responses and the well-known URI `/.well-known/est/[label/]<operation>`. EST requires TLS. Appendix A.2 compares EST to ACME, CMP, SCEP and BRSKI and explains the choice.

**ATNA.** ATNA ITI-19 requires TLS authentication of nodes with X.509 certificates and states that it does not specify how certificates and keys are obtained or exchanged (ITI TF-2: 3.19.6.5). CLM addresses that provisioning step. ATNA does not currently address certificate revocation checking (OI-6).

**ISO 17090.** ISO 17090 (health informatics, public key infrastructure) defines, among other things, certificate profiles (Part 2) and CA policy requirements (Part 3). CLM defines no certificate content or CA policy, so it neither requires nor conflicts with ISO 17090; a domain option could reference ISO 17090-2 content. See A.3. **[Editorial note: based on public abstracts only; verify against the purchased text.]**

#### X.4.1.6 Enrollment Service capability checklist

The proposal lists capabilities of a CA/RA that CLM-adopting deployments depend on but CLM does not test. A checklist of what an adopting organization should ask of a PKI product:

- Issues certificates according to externally supplied certificate profiles (validity, KU/EKU including custom OIDs).
- Algorithm agility (RSA, ECDSA; ability to add new algorithms).
- Modular registration: EST enabled with options above. ACME/others optional.
- Authentication and authorization configuration (trust roots; allow-lists).
- Revocation publication (CRL, delta CRL, OCSP) with documented behaviour.
- Operator functions: revocation, audit, archive of issued certificates, dashboards.

#### X.4.1.7 Device identity and physical components

A device may contain several physical components, one of which holds the private key (for example a security module or main board) and which may be replaced during repair. The cryptographic identity then needs a defined relationship to the physical device. In regulatory contexts a device is usually identified by a UDI or serial number, but these markings are not cryptographically bound to a key (see X.4.1.1). Replacement options: **[Editorial note: from OR.NET Annex E]**

| Option | Description | Assessment |
|--------|-------------|------------|
| Move the private key | Extract the key from the old component and insert it in the new one. | Not feasible: enrollment relies on keys being non-extractable; a defective component cannot be read; the old component could still enroll. |
| New identity, dynamic issuing | A new identity and device identity certificate are generated when the component is replaced (by a technician after replacement, or before replacement in a secure facility). The new identity must be distinguishable from the old. | Feasible; places high security burden on whoever may issue device identity certificates. |
| Identity = key-holding component | The identity names the component that holds the keys, not the device. The component can be replaced without reconfiguration, but the old identity must be revoked and the new one approved at the Enrollment Service. | Feasible; the identity no longer matches printed markings such as the UDI. |
| Same identity, new certificate | A new device identity certificate with the same identity is issued for the replacement component. | Feasible only if the Enrollment Service can distinguish the two certificates (identity plus a differentiator, i.e. effectively a new identity) and revokes everything issued under the old one. |

CLM does not choose among these. The manufacturer decides, provided that the identity presented in the certificate is unique. Consequences for CLM actors are specified in X.1.1.2 and 3.Y3 (identity of the CSR must match the authenticating credential; an administrator must be able to revoke or replace an approved identity). Domain options may bind the identity to a UDI-derived value (for example the SDC Certificate Content Option).

### X.4.2 Use Cases

#### X.4.2.1 Use Case #1: Initial enrollment with a device identity certificate

##### X.4.2.1.1 Use Case Description

A hospital acquires a new device that carries a device identity certificate. The PKI administrator registers the Secure Node's identity on the Enrollment Service. The installer connects the Secure Node and gives it the service address and a trust anchor (or, with the Bootstrap option, the trust anchor fingerprint). The Secure Node enrolls automatically; no CSR file is transferred by hand.

##### X.4.2.1.2 Process Flow

![Figure X.4.2.1-1: Initial enrollment with device identity certificate](media/fig-X.4.2.1-initial-idevid.png)

**Figure X.4.2.1-1: Initial enrollment with a device identity certificate**

###### X.4.2.1.2.1 Pre-conditions

- The Enrollment Service trusts the issuer of the device identity certificate (configured by the administrator, who verified its authenticity).
- The Secure Node's identity is registered in the approved list (or will be, in time for a retry).
- The Secure Node holds the Enrollment Service URI and a trust anchor with which to authenticate the Enrollment Service (or, with the Bootstrap Distribution of CA Certificates Option, the expected trust anchor fingerprint).

###### X.4.2.1.2.2 Main Flow

1. Secure Node calls Get CA Certificates, authenticating the server with its configured trust anchor (or, with the Bootstrap option, verifying the chain against the fingerprint), and installs the trust anchors.
2. Secure Node generates a key pair and a CSR whose identity matches its device identity certificate.
3. Secure Node calls Enroll Certificate, authenticating with its device identity certificate.
4. Service authenticates and authorizes, obtains issuance from the CA, and returns the operational certificate; or returns 202 (pending) and the Secure Node retries.
5. Secure Node installs the certificate and starts to use it.

###### X.4.2.1.2.3 Post-conditions

The Secure Node has a valid operational certificate and trust anchors.

#### X.4.2.2 Use Case #2: Initial enrollment with a one-time credential

##### X.4.2.2.1 Use Case Description

The Secure Node has no device identity certificate (for example software-only services, older devices). The administrator creates a one-time credential and gives it to the installer.

##### X.4.2.2.2 Process Flow

![Figure X.4.2.2-1: Initial enrollment with a one-time credential](media/fig-X.4.2.2-initial-otp.png)

**Figure X.4.2.2-1: Initial enrollment with a one-time credential**

###### X.4.2.2.2.1 Pre-conditions

- The administrator has created a one-time credential on the Enrollment Service, bound to the expected identity and certificate profile, and delivered it out-of-band to the installer.
- The Secure Node holds the Enrollment Service URI and a trust anchor with which to authenticate the Enrollment Service (or, with the Bootstrap Distribution of CA Certificates Option, the expected trust anchor fingerprint).

###### X.4.2.2.2.2 Main Flow

As X.4.2.1.2.2, except that in step 3 the Secure Node authenticates with the one-time credential (HTTP authentication over TLS) instead of a device identity certificate.

###### X.4.2.2.2.3 Post-conditions

As X.4.2.1.2.3; the credential is spent and cannot be reused.

#### X.4.2.3 Use Case #3: Unattended renewal and trust anchor refresh

##### X.4.2.3.1 Use Case Description

Before the operational certificate expires, the Secure Node renews it using the existing certificate for authentication. CA certificates are refreshed so that CA rollover does not cause an outage.

##### X.4.2.3.2 Process Flow

![Figure X.4.2.3-1: Unattended renewal](media/fig-X.4.2.3-renewal.png)

**Figure X.4.2.3-1: Unattended renewal and trust anchor refresh**

###### X.4.2.3.2.1 Pre-conditions

- The Secure Node holds a valid operational certificate and installed trust anchors.
- The Enrollment Service is reachable.

###### X.4.2.3.2.2 Main Flow

1. Periodically, and before renewal, the Secure Node calls Get CA Certificates (validated by installed anchors) and updates its trust store.
2. When remaining validity falls below the renewal threshold the Secure Node calls Re-enroll Certificate, authenticating with its current certificate.
3. The Service issues the replacement (or replies 202 and the Secure Node retries).
4. The Secure Node installs the new certificate and switches to it without interrupting service where the Secure Node architecture allows.

###### X.4.2.3.2.3 Post-conditions

The Secure Node holds a new operational certificate. On failure the Secure Node raises an alert; if the certificate has expired it falls back to Use Case 1 or 2.

#### X.4.2.4 Use Case #4: Deployment without an enterprise PKI

##### X.4.2.4.1 Use Case Description

An organization with no enterprise PKI deploys an off-the-shelf Enrollment Service (commercial or open source) that implements this profile. Secure Nodes use the same transactions; no self-signed certificates and no disabling of path validation.

##### X.4.2.4.2 Process Flow

![Figure X.4.2.4-1: Deployment without an enterprise PKI](media/fig-X.4.2.4-no-pki.png)

**Figure X.4.2.4-1: Deployment without an enterprise PKI**

###### X.4.2.4.2.1 Pre-conditions

An off-the-shelf Enrollment Service implementing this profile is installed and reachable by the Secure Nodes.

###### X.4.2.4.2.2 Main Flow

As Use Cases 1 to 3. Only the existence of the service differs; no actors, transactions or options are added. An ad-hoc (direct-trust) profile is **not** part of CLM (OI-17). **[Editorial note: the OR.NET ad-hoc profile; see A.1.]**

###### X.4.2.4.2.3 Post-conditions

Secure Nodes hold operational certificates validated by a common trust anchor; no self-signed certificates and no disabled path validation are needed.

## X.5 CLM Security Considerations

CLM is itself a security profile. The threats below are a starting point. **[Editorial note: adapted from the OR.NET STRIDE analysis (Annex D, incomplete in the source). OR.NET is not a normative standard, so this note and the mentions below are removed from the final text.]**

| Threat | Mitigation |
|--------|------------|
| Attacker installs a malicious trust anchor or CA certificate on a Secure Node | Authenticate the server with a trust anchor configured before first use, or out-of-band fingerprint verification (X.1.1.1 req. 3, X.2.2); restrict who may configure the Enrollment Service URI and anchors to authorized users. |
| Attacker adds a malicious identity to the approved list | Only authorized administrators may change the list (X.1.1.2 req. 4); change events audited. |
| Tampered identity information (e.g. relabeled device) | Do not rely on printed identifiers (X.4.1.1); allow tamper-evident display of identity on the Secure Node. Manufacturer to include in risk analysis. |
| Stolen one-time credential | Single use, short expiry, bound to expected identity. |
| Compromised Secure Node requests additional capabilities (privilege escalation through EKUs) | Enrollment Service issues only configured/understood extensions; may require administrator confirmation when a known identity requests more privileges. **[Editorial note: OR.NET Annex C describes the trade-off between putting EKUs in the identity certificate (more control, more operations) and not (OI-4).]** |
| Man-in-the-middle on enrollment | TLS required by EST; Secure Node validates the server against installed anchors. |
| Enrollment Service unavailable at renewal time | Renewal begins early, retries with back-off; alert before expiry. |
| Revoked/compromised certificates | **Relying-party revocation checking is out of CLM transactions, and ATNA has no revocation-checking requirement to link to (OI-6).** Guidance: CRLs allow frequent update with long validity to tolerate disconnected networks; short certificate lifetimes limit exposure; devices should distinguish *revoked*, *expired* and *revocation status unknown*, and avoid presenting clinical users with alarms they cannot act on. OCSP being removed as a CA/Browser Forum requirement applies to public web PKI **[VERIFY]** and should not be assumed for private PKI. **[Editorial note: guidance derived from OR.NET Annex F.]** |

Cryptography: algorithms and key sizes are set by the configured certificate profile and national guidance. **[Editorial note: OR.NET references BSI TR-02102-1; a US or IHE-wide reference is an open item.]** Private keys should be held in protected storage (TPM/HSM) where available.

CLM audit requirements are placeholders (X.3, 3.Y3.6; see OI-5, OI-19).

## X.6 CLM Cross Profile Considerations

**ATNA (Audit Trail and Node Authentication).** ATNA requires Secure Nodes to authenticate using X.509 certificates (ITI-19 Authenticate Node). A Secure Node that provides CLM and ATNA uses the same operational certificate for both. CLM addresses the provisioning gap in ATNA. ATNA does not require certificate revocation checking (OI-6).

**Domain options.** CLM is reusable infrastructure. A domain that needs additional certificate content or identity binding defines an option that references CLM, in the way ATNA lists the Radiology Audit Trail Option and points to RAD TF-3. Such an option may define:

- **Certificate content**: required EKUs/KUs, SAN and subject structure, validity, algorithms, expected CA path (for example IHE-RO bindings of DICOM AE Title; IHE-DEV SDC device identifiers and SDC-specific EKUs).
- Any **domain-specific identity binding**.

Certificate content is conveyed to the Secure Node via Get CSR Attributes [ITI-Y2] and enforced by the Enrollment Service when issuing. Domain options **shall not** modify CLM transactions; they constrain content. **[Editorial note: placeholder; the final option structure depends on the domains' decisions.]**

![Figure X.6-1: Domain extension points](media/fig-X.6-1-domain-extension.png)

**Figure X.6-1: Domain extension points**

**DICOM / DICOMweb / HL7 / FHIR.** The transport security of these standards uses certificates but does not define how they are obtained; CLM fills that gap.

**IEEE 11073 SDC / IHE DEV SDPi.** SDC has its own certificate and trust requirements (participant key purpose EKUs, peer-level allow/deny decisions, SDC-specific alerting on certificate problems) that do not apply to a modality or PACS. They are therefore **not in CLM**; they are defined in a separate supplement, the *SDPi Certificate Management Extension*, which populates SDPi Appendix 2:C.3 and 2:C.4. The CLM hook is the SDC Certificate Content Option (X.2.3).

---

## Appendices to Volume 1

### Appendix A – Source Concept Mapping, Protocol Comparison, and Gap Analysis (informative)

> **[Editorial note: Appendix A is candidate material gathered during drafting (source-concept mapping, protocol comparison, vendor evidence, ISO 17090 and RTSEC analysis). Some of it may become appendices of the final profile; the rest is background for the Work Group. It is kept here deliberately, and it is the one place where OR.NET is named.]**

#### A.1 Mapping of OR.NET concepts to CLM and commodity PKI terminology

The goal is to use terms and mechanisms vendors already implement. Where OR.NET has no commodity counterpart, it is marked **GAP**.

| OR.NET concept | Commodity PKI / EST equivalent | CLM treatment |
|----------------|--------------------------------|---------------|
| Mediator | EST server / RA in front of a CA | *Enrollment Service* actor |
| Approval Mediator | EST server supporting 202/`Retry-After` | Baseline Enrollment Service behavior (X.1.1.2, req. 5) |
| Participant / Enrollment participant | EST client | *Secure Node* actor |
| Enrollment certificate (manufacturer-issued) | IEEE 802.1AR **IDevID** | Device identity certificate, baseline (X.1.1.1 req. 4, X.1.1.2 req. 2) |
| SDC / communication certificate | 802.1AR **LDevID**; operational certificate | Operational certificate |
| Enrollment root certificate | Trusted issuer of IDevIDs configured at the RA | Configured at Enrollment Service (X.1.1.2 req. 2) |
| Identity-based zero-touch flow | EST client-certificate authentication + registration allow-list | Baseline (X.1.1.2 req. 2) |
| Device approval flow | EST 202-pending (RFC 7030 §4.2.3) + admin approval | Baseline (X.1.1.2 req. 5) |
| Password flow / OTP | EST HTTP-based auth (RFC 7030 §3.2.3) | One-Time Credential Option (X.2.1) |
| List of approved identities | RA registration database / allow-list | Enrollment Service req. 4 |
| CSR with requested EKUs | PKCS#10 with extensionRequest; advertised by `/csrattrs` | ITI-Y2 / ITI-Y3 |
| Mediator issues subset of requested EKUs (R24) | Standard RA policy behaviour | Enrollment Service req. 3 |
| Trusted certificate bundle (signed) | EST `/cacerts` (+ rollover); possibly TUF-like or CMS-signed distribution | **GAP**: signed bundle not in EST; see OI-4 |
| Enrollment OID EKU (R19) | None standard | **GAP**: not required in CLM; OI-4 |
| EKU in enrollment certificate (Variant 2) | RA-checked entitlements from IDevID extensions | Not required; OR.NET Annex C rationale retained |
| `simplereenroll` not used (R14) | EST `/simplereenroll`, supported by common EST servers **[VERIFY]** | **CONFLICT**: CLM requires it (OI-3). Note RFC 7030 §4.2.2 requires CSR Subject/SAN identical to the certificate being renewed, so identity changes require a fresh Enroll |
| Ad-hoc profile (manufacturer-signed certs, manual trust anchors/allow-lists) | Direct trust / peer pinning | Out of scope; the CLM answer for "no PKI" is an off-the-shelf EST service |
| Device identity vs. UDI, component replacement (Annex E) | 802.1AR identity in subject `serialNumber` / SAN hardwareModuleName **[VERIFY]** | Informative; OI-8 |
| Revocation rationale (Annex F): CRL with short update cycle | CRL / delta CRL; OCSP | Informative guidance only (X.5, OI-6) |
| CRL/ALERT_CONDITION behaviours | Device-side policy | Domain concern |
| Normative language SHALL/SHOULD/MAY, ICS tables | IHE Integration Statement / Conformance | IHE conventions apply |

**Disposition of SDC-specific rows.** The following rows are SDC-specific and are carried in the SDPi Certificate Management Extension, not CLM: Enrollment OID EKU, SDC EKUs and participant key purposes, signed trusted bundle, ad-hoc (direct-trust) profile, disabling system functions on missing EKUs, CRL-failure alerting, and peer allow-lists. The device identity / component replacement row stays here as a Volume 1 concept (X.4.1.7).

**Source quality note.** The OR.NET repository is an early draft: its abstract is placeholder text, several definitions are "TODO", the password-flow section is empty and the STRIDE table has template rows. The mapping above reflects the text as found, not final OR.NET positions.

#### A.2 Enrollment protocol comparison (basis for OI-2)

| | EST (RFC 7030) | ACME (RFC 8555) | Lightweight CMP (RFC 9483) | SCEP (RFC 8894) | BRSKI (RFC 8995) |
|---|---|---|---|---|---|
| Designed for | Device/client enrollment over HTTPS | Web servers with domain validation | Industrial/IoT PKI management | Legacy device enrollment | Zero-touch bootstrap with manufacturer voucher |
| Initial enroll / renew | `simpleenroll` / `simplereenroll` | New order (renewal via new order) | `ir`/`cr` / `kur` | PKCSReq / renewal | Uses EST after voucher |
| Identity proof | Client cert (IDevID), HTTP credential | DNS/HTTP challenges; device attestation is IETF draft **[VERIFY]** | Signature-based, shared secret | Shared secret, existing cert | Manufacturer-signed voucher |
| Trust anchor delivery | `/cacerts` (+ rollover) | Out of band | In CMP messages | `GetCACert` | Voucher |
| CSR attribute hints | `/csrattrs` | Not applicable | Certificate templates | Not applicable | EST |
| Fit to headless internal devices | Good | Challenges assume public DNS/HTTP reachability; internal ACME CA possible | Good | Adequate; weaker security (legacy) | Needs manufacturer MASA infrastructure |
| Vendor support (IdenTrust, DigiCert, Keyfactor, Entrust, others) | SEE A.2.1 | **[VERIFY]** | **[VERIFY]** | **[VERIFY]** | **[VERIFY]** |

##### A.2.1 Vendor EST evidence (from public documentation found by web search; not tested)

| Vendor / product | Evidence found | Confidence |
|------------------|----------------|------------|
| DigiCert Trust Lifecycle Manager | EST guide lists `cacerts`, `simpleenroll`, `simplereenroll`; authentication by enrollment code or client certificate. `/csrattrs` not seen in the guide. | Documented (docs.digicert.com); `/csrattrs` **[VERIFY]** |
| DigiCert Device Trust Manager | Docs list `/simpleenroll`, `/simplereenroll`, `/cacerts`, `/csrattrs`, `/serverkeygen`. | Documented |
| Keyfactor EJBCA | EJBCA documents EST (RFC 7030) since 6.11, an Enterprise feature; the (old, 6.15) page seen lists `cacerts` and `simplereenroll`; server-side key generation was unsupported then. Current `/csrattrs` and 202 behaviour not confirmed. | Weak/outdated **[VERIFY current release]**; Keyfactor's commercial product lines not checked |
| Entrust (Certificate Enrollment Gateway; PKIaaS) | Enrollment Gateway documents RFC 7030 EST (also ACMEv2, CMPv2, SCEP); PKIaaS has EST certificate profiles. Certificate Hub EST support not confirmed. | Documented for Gateway; operations supported **[VERIFY]** |
| IdenTrust | Nothing found in public sources. | **Unknown** [VERIFY with vendor] |
| Open source / other (informative) | OpenXPKI has an EST endpoint (documentation hit); Infisical documents EST enrollment. | Documented, not evaluated |

Consequences: client-certificate authentication, `simplereenroll` and one-time-credential (HTTP) authentication look broadly available; `/csrattrs`, 202-pending and rollover certificates vary and are the items to ask vendors about first (OI-2, OI-18).

Rationale for choosing EST: it is the protocol that natively carries identity-based client authentication, trust-anchor distribution, renewal, CSR attribute hints and a "pending" state, which are exactly the needs in the work item and in OR.NET, and OR.NET also selected EST. ACME is recorded as a possible later option (modular RA per the proposal); CMP is a candidate if vendor evidence shows stronger support.

#### A.3 ISO 17090 synergy / gap analysis (preliminary)

*Basis:* publicly available scope descriptions, catalogue abstracts and tables of contents only (Parts 1–5 appear to exist; Part 4 had a 2026 edition, Part 5 is 2017); ISO 17090 text was not available to the editor. Each row marked **[VERIFY against purchased text]**. The kickoff plan item "Assess applicability of ISO 17090" is not complete.

Publicly described structure (verify): Part 1, *Overview of digital certificate services*, defines basic concepts and interoperability requirements and lists devices among the healthcare entities; Part 2, *Certificate profile*, defines certificate profiles for health information exchange within and across organizations and jurisdictions and includes a device identity certificate profile; Part 3, *Policy management of certification authority*, covers CA policy requirements.

| Topic | Synergy | Gap / risk | Action |
|-------|---------|------------|--------|
| Certificate content for devices (Part 2) | A domain option or national profile could adopt the Part 2 device identity profile unchanged, supplied through `/csrattrs` and CA templates. | Whether commercial CAs can issue Part 2 extensions (e.g. certificate policy identifiers, healthcare-specific attributes) from standard templates **[VERIFY]**. Part 2 is a *content* profile; it defines no enrollment protocol. | Compare Part 2 device fields to X.4.1.4; decide whether a domain option normatively references Part 2. |
| Certificate services overview (Part 1) | Terminology and entity model (organization, person, device, application) may align with CLM's Secure Node actor. | Part 1 is oriented to healthcare professionals and organizations; role of devices needs checking. | Review entity definitions; align glossary. |
| CA policy (Part 3) | A deployment using a healthcare CA may need Part 3 conformance. | CA governance is outside CLM; commodity PKI vendors may not claim it. | State in X.4.1.6 that CLM neither requires nor precludes Part 3-conformant CAs. |
| Part 4: digital signatures for healthcare documents (ISO 17090-4; 2026 edition per ISO catalogue listing) | Healthcare signature profiles (CAdES/XAdES/PAdES/JAdES per catalogue abstract) relate to the kickoff item "electronic signature use cases". | CLM addresses TLS/device authentication certificates; signature certificates have different key usages and may need other enrollment channels (OI-13). | Decide whether a sibling profile is needed; no CLM dependency. |
| Part 5: authentication using healthcare PKI credentials (ISO 17090-5:2017) | Describes procedures for validating an entity's credential in healthcare information systems per catalogue abstract; directly relevant to how relying parties validate CLM-issued certificates (X.5, OI-6). | Scope reportedly excludes authorization and signature formats. Whether it covers device-to-device TLS authentication is unknown. | Read Part 5 validation procedures; align CLM relying-party guidance (X.5) and ATNA ITI-19. |
| Interoperability across organizations | ISO 17090 targets cross-organization trust; CLM focuses on a single organization's PKI. | Cross-organization trust (bridge CA, cross certification) is untreated. | Note as future work. |
| Terminology | None identified | ISO terms may conflict with IETF/IEEE usage | Glossary review |

#### A.4 IHE-RO RTSEC synergy / gap analysis (placeholder)

The editor had no RTSEC document. Public searches did not locate it. The proposal states only that RTSEC/IHE-RO independently identified the same problem for DICOM TLS and related communication. **No claims about RTSEC content are made here.** The editor does not know where RTSEC material is published; the proposal and kickoff email identify the RTSEC/IHE-RO co-chair and mention an RTSEC monthly meeting, so the material should be requested from the co-chair directly. Pointers for the RTSEC co-chair to check: the "Security Considerations" sections of the IHE-RO Technical Framework Rev 3.0 Vol 1 (2025-09-05) and DICOM Supplement 230 (secure transport connection profiles based on BCP 195), which CLM's TLS requirement (X.1.1.2) should stay consistent with. To be completed by the RTSEC co-chair (proposal editor):

| Topic | Question for RTSEC | Possible synergy | Possible gap |
|-------|--------------------|------------------|--------------|
| Certificate profile | What are RTSEC's EKU, SAN and subject requirements for treatment delivery, planning, OIS and archive actors? | Express as a domain option via `/csrattrs`. | Conflicts with X.4.1.4 baseline? |
| Identity binding | How are AE Titles bound to certificates? | Domain identity binding in X.6. | AE Title not certificate-native; SAN encoding needed. |
| Enrollment | What enrollment mechanism does RTSEC assume or require? | If EST, adopt CLM directly. | If manual or other protocol, define migration. |
| Trust | What trust-store and CA-path expectations? | "Narrowed PKI path" (proposal). | Could require CA path algorithm constraints that CLM leaves to profile. |
| Revocation | CRL/OCSP expectations? | Align with OI-6. | |
| Validity and renewal | Expected lifetimes and renewal processes? | CLM renewal | |
| ISO 17090 | Does RTSEC reference it? | Common reference | |

---

# Volume 2 - Transactions

## 3.Y1 Get CA Certificates [ITI-Y1]

### 3.Y1.1 Scope

The Secure Node retrieves the current CA certificates, which it installs as trust anchors and for path building. Used during initial enrollment and periodically thereafter.

### 3.Y1.2 Actor Roles

**Table 3.Y1.2-1: Actor Roles**

| Actor | Role |
|-------|------|
| Secure Node | Requests CA certificates |
| Enrollment Service | Returns CA certificates |

**Transaction text specifies behavior for each role. The behavior of actors in other transactions is specified in those transactions.**

### 3.Y1.3 Referenced Standards

- IETF RFC 7030 *Enrollment over Secure Transport*, §4.1, as updated by RFC 8951 (transfer encodings and ASN.1 clarification)
- IETF RFC 5280 *Internet X.509 PKI Certificate and CRL Profile*
- IETF RFC 9110 HTTP Semantics
- BCP 195 (RFC 8996, RFC 9325, RFC 9852); ITI TF-2: 3.19.6.2.x STX: TLS 1.3 Default with TLS 1.2 Fallback Option (placeholder, CP-ITI-1332)

### 3.Y1.4 Messages

*Interaction: Secure Node → Enrollment Service: Get CA Certificates Request; response returned.*

![Interaction diagram](media/fig-3.Get-CA-Certificates-interaction.png)


#### 3.Y1.4.1 Get CA Certificates Request Message

##### 3.Y1.4.1.1 Trigger Events

- The Secure Node has no trust anchors for the Enrollment Service (first use).
- A periodic trust anchor refresh is due, or an operational certificate renewal is about to start.
- Certificate validation of the Enrollment Service fails after a CA rollover.

##### 3.Y1.4.1.2 Message Semantics

HTTP `GET` to `https://<host>/.well-known/est/[<label>/]cacerts` as defined in RFC 7030 §4.1.

##### 3.Y1.4.1.3 Expected Actions

The Enrollment Service returns the CA certificate set (HTTP 200, `application/pkcs7-mime`, "certs-only"), including any rollover certificates it wishes to distribute.

#### 3.Y1.4.2 Get CA Certificates Response Message

##### 3.Y1.4.2.1 Trigger Events

Receipt of the request.

##### 3.Y1.4.2.2 Message Semantics

Per RFC 7030 §4.1.3.

##### 3.Y1.4.2.3 Expected Actions

- On **first use**, the Secure Node authenticates the server using a trust anchor configured before first use. A Secure Node that supports the Bootstrap Distribution of CA Certificates Option (X.2.2) with no such trust anchor shall verify the returned chain against an out-of-band trust anchor fingerprint before installing it; if verification fails it shall not install the certificates and shall report the failure.
- On **refresh**, the TLS connection is validated against the already installed anchors; the Secure Node shall treat the response as authorized only on that basis.
- The Secure Node shall add new anchors without discarding existing ones until the old chain is no longer needed for validating peers, to avoid interruption.

### 3.Y1.5 Protocol Requirements

- TLS shall be used as specified in X.1.1.1 requirement 10 and X.1.1.2 requirement 7. The Secure Node validates the server certificate per RFC 5280 path validation (and for first use per the rule above).
- The Enrollment Service shall return only certificates that it is authoritative to distribute as trust anchors for the organization.

### 3.Y1.6 Security Considerations

#### 3.Y1.6.1 Security Audit Considerations

CLM defines no audit events for this transaction as a *requirement*. When grouped with ATNA, the Enrollment Service should record CA certificate distribution requests (informative).

---

## 3.Y2 Get CSR Attributes [ITI-Y2]

### 3.Y2.1 Scope

The Secure Node asks the Enrollment Service which attributes (for example key type and algorithm, extension requests such as EKUs) it should include in its CSR. This is the standard extension point by which options defined in a domain convey certificate content, for example Extended Key Usages (EKUs), SAN structure and key type, to the Secure Node (X.6). RFC 7030 makes it optional for servers.

### 3.Y2.2 Actor Roles

**Table 3.Y2.2-1: Actor Roles**

| Actor | Role |
|-------|------|
| Secure Node | Requests CSR attributes |
| Enrollment Service | Returns CSR attributes |

### 3.Y2.3 Referenced Standards

- IETF RFC 7030 §4.5 as replaced/updated by RFC 8951 §4 and RFC 9908; RFC 2986 PKCS#10; RFC 5280

### 3.Y2.4 Messages

*Interaction: Secure Node → Enrollment Service: Get CSR Attributes Request; response returned.*

![Interaction diagram](media/fig-3.Get-CSR-Attributes-interaction.png)


#### 3.Y2.4.1 Get CSR Attributes Request Message

##### 3.Y2.4.1.1 Trigger Events

Before building a CSR for Enroll or Re-enroll.

##### 3.Y2.4.1.2 Message Semantics

HTTP `GET` to `…/est/[<label>/]csrattrs` over TLS, authenticated as the corresponding enrollment transaction would be.

##### 3.Y2.4.1.3 Expected Actions

Return the attributes per RFC 7030 §4.5.2 (HTTP 200) or HTTP 204/404/501 if there are none or the operation is unsupported.

#### 3.Y2.4.2 Get CSR Attributes Response Message

##### 3.Y2.4.2.1 Trigger Events

Receipt of request.

##### 3.Y2.4.2.2 Message Semantics

`application/csrattrs` body as defined by RFC 7030 §4.5.2.

##### 3.Y2.4.2.3 Expected Actions

The Secure Node shall include the requested attributes it is capable of supporting. A Secure Node shall **not** request extensions (for example EKUs) for functions it does not implement, and may request fewer than the maximum. **[Editorial note: OR.NET R17, R18.]** If an attribute a function depends on is absent from the issued certificate the Secure Node shall not perform that function; options define the consequences, for example user notification and logging. **[Editorial note: OR.NET R25/R26; SDPi R1542/R1543.]** The Enrollment Service is not obliged to issue what is requested; the Secure Node shall inspect the issued certificate.

### 3.Y2.5 Protocol Requirements

As ITI-Y1.

### 3.Y2.6 Security Considerations

#### 3.Y2.6.1 Security Audit Considerations

None required.

---

## 3.Y3 Enroll Certificate [ITI-Y3]

### 3.Y3.1 Scope

The Secure Node submits a CSR authenticated by an initial credential and receives its first operational certificate.

### 3.Y3.2 Actor Roles

**Table 3.Y3.2-1: Actor Roles**

| Actor | Role |
|-------|------|
| Secure Node | Submits CSR |
| Enrollment Service | Authenticates, authorizes, issues |

### 3.Y3.3 Referenced Standards

- IETF RFC 7030 §4.2.1, §3.2.3, §3.3, §3.5, §4.2.3
- IETF RFC 2986, RFC 5280, RFC 7468 (PEM, for any text export), IEEE 802.1AR-2018
- IETF RFC 9266 (TLS 1.3 channel binding) **[VERIFY]** for proof-of-possession linking

### 3.Y3.4 Messages

*Interaction: Secure Node → Enrollment Service: Enroll Certificate Request; response returned.*

![Interaction diagram](media/fig-3.Enroll-Certificate-interaction.png)


#### 3.Y3.4.1 Enroll Certificate Request Message

##### 3.Y3.4.1.1 Trigger Events

The Secure Node has trust anchors and no valid operational certificate, or a Re-enroll is not possible (expired or identity change).

##### 3.Y3.4.1.2 Message Semantics

HTTP `POST` to `…/est/[<label>/]simpleenroll`; body is a base64 PKCS#10 CSR (`application/pkcs10`).

- By default: TLS client certificate authentication using the device identity certificate. The CSR identity shall equal the identity in that certificate. **[Editorial note: OR.NET R16.]**
- With the One-Time Credential Option: HTTP authentication per RFC 7030 §3.2.3.
- The CSR may omit proof-of-possession linking. The Enrollment Service shall accept a CSR without linking; it may require it for specific identities. **[Editorial note: OR.NET R22.]**
- RFC 7030 `fullcmc` and `serverkeygen` are not used by CLM.

##### 3.Y3.4.1.3 Expected Actions

The Enrollment Service shall:

1. authenticate the Secure Node;
2. verify the identity is authorized (approved list or valid one-time credential);
3. verify the CSR identity matches the authenticated identity;
4. issue a certificate conforming to the configured certificate profile, containing only extensions it understands or is configured to issue, and possibly a subset of those requested;
5. respond 200 with the certificate; **or**, for a service that supports administrator approval, 202 with `Retry-After` if the identity is not yet approved and not denied (X.1.1.2, requirement 5); otherwise 401/403/4xx on failure.

#### 3.Y3.4.2 Enroll Certificate Response Message

##### 3.Y3.4.2.1 Trigger Events

Completion of request processing.

##### 3.Y3.4.2.2 Message Semantics

HTTP 200 `application/pkcs7-mime` (certs-only), containing the issued certificate (RFC 7030 §4.2.3). HTTP 202 with `Retry-After` indicates pending.

##### 3.Y3.4.2.3 Expected Actions

- 200: Secure Node validates that the certificate corresponds to its key and requested identity, installs it, and enables the functions it supports. It shall disable functions whose required attributes are missing.
- 202: Secure Node waits for the indicated period (with a configurable maximum) and repeats the request.
- Error: Secure Node retries with back-off and alerts an administrator after a configurable number of failures.

### 3.Y3.5 Protocol Requirements

TLS as specified in X.1.1.1 requirement 10 and X.1.1.2 requirement 7. The Secure Node shall verify the server using installed anchors. Enrollment Service shall limit changes to approved identities/credentials to authenticated, authorized administrators.

### 3.Y3.6 Security Considerations

#### 3.Y3.6.1 Security Audit Considerations

Placeholder, pending OI-19. If grouped with ATNA (X.3) the Enrollment Service would record candidates such as: enrollment request received, authentication result, authorization decision (approved/pending/denied), certificate issued (serial number, identity, profile), one-time credential consumed. **[WG DECISION]** Specific audit message definitions (event codes, DICOM/RFC 3881 or FHIR AuditEvent) are TBD; see OI-5.

#### 3.Y3.6.2 Secure Node Specific Security Considerations

Key generation and storage; protect initial credentials; do not log credentials.

#### 3.Y3.6.3 Enrollment Service Specific Security Considerations

Rate-limit enrollment attempts; protect the approved-identity list and issuer configuration; follow X.5.

---

## 3.Y4 Re-enroll Certificate [ITI-Y4]

### 3.Y4.1 Scope

The Secure Node replaces its operational certificate before or shortly after expiry, authenticating with the certificate being replaced.

### 3.Y4.2 Actor Roles

**Table 3.Y4.2-1: Actor Roles**

| Actor | Role |
|-------|------|
| Secure Node | Submits renewal CSR |
| Enrollment Service | Issues replacement |

### 3.Y4.3 Referenced Standards

IETF RFC 7030 §4.2.2; RFC 2986; RFC 5280.

### 3.Y4.4 Messages

*Interaction: Secure Node → Enrollment Service: Re-enroll Certificate Request; response returned.*

![Interaction diagram](media/fig-3.Re-enroll-Certificate-interaction.png)


#### 3.Y4.4.1 Re-enroll Certificate Request Message

##### 3.Y4.4.1.1 Trigger Events

Remaining validity of the operational certificate falls below the renewal threshold. Recommended default: renew when about one third of the lifetime remains, with a floor allowing multiple retry attempts before expiry **[WG DECISION; WG to confirm]**.

##### 3.Y4.4.1.2 Message Semantics

HTTP `POST` to `…/est/[<label>/]simplereenroll`, `application/pkcs10`, with the current operational certificate as TLS client certificate. Per RFC 7030 §4.2.2 the CSR Subject and SubjectAltName shall be identical to those of the certificate being replaced; the Secure Node may use a new key pair (re-key) or the same key.

##### 3.Y4.4.1.3 Expected Actions

The Enrollment Service authenticates the client certificate (valid, issued by the service's CA, not revoked per its own policy), applies the certificate profile and issues. Changes to identity are not allowed via re-enrollment; those require ITI-Y3.

#### 3.Y4.4.2 Re-enroll Certificate Response Message

##### 3.Y4.4.2.1 Trigger Events

Completion of request processing.

##### 3.Y4.4.2.2 Message Semantics

As ITI-Y3.

##### 3.Y4.4.2.3 Expected Actions

The Secure Node installs the new certificate **without** interrupting active connections where the Secure Node architecture allows, and removes the old one once no longer needed. If the Secure Node's certificate has expired, or re-enrollment is refused, it shall fall back to ITI-Y3 using an initial credential and shall alert an administrator.

### 3.Y4.5 Protocol Requirements

As ITI-Y3.

### 3.Y4.6 Security Considerations

#### 3.Y4.6.1 Security Audit Considerations

As ITI-Y3.6.1.

---

## Appendices to Volume 2

### Appendix A – Not applicable

### Appendix B – Not applicable

### Namespace Additions for Volume 2

None. The EST media types and well-known URIs are defined by RFC 7030.

---

# Volume 3 - Content Modules

## 5 IHE Namespaces, Concept Domains and Vocabularies

### 5.1 IHE ITI Namespaces

Not applicable.

### 5.2 IHE ITI Concept Domains

Not applicable.

### 5.3 IHE ITI Format Codes and Vocabularies

Not applicable.

#### 5.3.1 IHE Format Codes

Not applicable.

#### 5.3.2 IHEActCode Vocabulary

Not applicable.

#### 5.3.3 IHERoleCode Vocabulary

Not applicable.

## 6 ITI HL7 V3 CDA Content Modules

Not applicable.

## 7 ITI DICOM Content Definitions

Not applicable. Domain-specific certificate content is defined by domain options (X.6), not by this supplement.

## Appendices to Volume 3

Not applicable.

---

# Volume 4 - National Extensions

## 3 National Extensions for <Country Name or IHE Organization>

### 3.1 Comments

Not applicable at this stage.

### 3.2 IHE <Country Name> Scope of Changes

Not applicable. National extensions may later reference national PKI policy and cryptographic guidance (for example BSI TR-02102-1). **[Editorial note: referenced by OR.NET.]**

### 3.3 CLM Profile

Not applicable.

## 4 National Extensions for <Country Name or IHE Organization>

Not applicable.

## Appendices to Volume 4

Not applicable.
