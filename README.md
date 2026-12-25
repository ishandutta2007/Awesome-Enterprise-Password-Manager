# Awesome-Enterprise-Password-Manager

## Top Enterprise Password Manager Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Zero-Knowledge Team Password Vaults, Passkey & WebAuthn Management, Shared Credential Governance, PAM & Secrets Management, Cross-Platform Clients & Hardware Security Key Integration*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Password Managers**. These zero-knowledge vaults, browser/mobile clients, and team credential platforms protect organizational logins, API keys, TOTP 2FA seeds, SSH keys, and passkeys—offering SSO/SCIM user provisioning, role-based shared collections, password health/breach auditing, emergency recovery, and automated offboarding revocation.



**Examples** include Rippling RPass (Password Manager), 1Password Business, Dashlane Business, Bitwarden Enterprise, LastPass Business, Keeper Security, Proton Pass for Business, NordPass Business, RoboForm for Business, and Enpass Business (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship zero-knowledge enterprise password servers and clients (Bitwarden, Vaultwarden, Passbolt, Padloc, Psono, KeePassXC, Buttercup), DevOps & infrastructure secrets vaults (Infisical, OpenBao), and CLI/browser/mobile password utilities — ideal for CISOs, IT administrators, SecOps engineers, and privacy-focused organizations.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Rippling RPass (Password Manager)](https://rippling.com)** | HRIS-connected enterprise password manager automatically provisioning, sharing, and revoking team credentials, 2FA tokens, and passkeys based on employee role, department, and onboarding/offboarding status. | Starts at **$8/user/month** for Rippling Unity (core workforce platform) + **$8/user/month** for IAM/IT add-on (plus base monthly fee) | **14-day free trial** for Rippling IT module (full access); no permanent free tier (6 months free for eligible venture-backed startups) |
| **[1Password Business](https://1password.com)** | Industry-leading enterprise password and passkey manager featuring Watchtower security alerts, SSO/SCIM provisioning, Secrets Automation, Travel Mode, and granular vault permissions. | **$19.95/month** flat (Teams Starter Pack, up to 10 users, billed annually); **$8.99/user/month** (Business, billed annually) | **14-day free trial** (no credit card required; full access to chosen tier features for all trial seats) |
| **[Dashlane Business](https://dashlane.com)** | Zero-knowledge enterprise credential management platform offering real-time phishing alerts, dark-web monitoring, Confidential SSO, SCIM directory sync, and Password Health scoring. | **$4/user/month** (Omnix Credential Protection, billed annually); **$8/user/month** (Omnix Password Management, billed annually) | **14-day free trial** (no credit card required; full access to Admin Console and vaulting; VPN restricted) |
| **[Bitwarden Enterprise](https://bitwarden.com)** | Open-source-backed cloud enterprise password and secrets manager delivering end-to-end AES-256 encryption, SSO/SCIM integration, event audit logs, Bitwarden Secrets Manager, and flexible cloud/self-hosted deployment. | **$6/user/month** (billed annually) or **$7/user/month** (billed monthly) | **14-day free trial** (full access to Enterprise features for provisioned seats; cancel anytime before 14 days) |
| **[LastPass Business](https://lastpass.com)** | Cloud password management and SSO solution providing centralized admin policies, shared team folders, dark-web credential monitoring, and federated directory integration. | **$4.00–$4.25/user/month** (Teams, up to 50 users, billed annually); **$7.00/user/month** (Business, unlimited users, billed annually) | **14-day free trial** (no credit card required; typically up to 10 test licenses with full tier functionality) |
| **[Keeper Security (Keeper Enterprise)](https://keepersecurity.com)** | Zero-trust, zero-knowledge enterprise password, passkey, and Privileged Access Management (PAM) platform featuring BreachWatch, RBAC enforcement, and Secrets Manager. | Starts around **$6/user/month** (Enterprise baseline, billed annually) | **14-day free trial** (no credit card required; unlimited user invitations and full access to RBAC, SSO/SCIM, and vaulting) |
| **[Proton Pass for Business](https://proton.me)** | End-to-end encrypted enterprise password and email-alias manager built by Proton under Swiss privacy laws with shared vaults, passkey support, and Sentinel threat protection. | **$1.99–$4.99/user/month** (Pass Essentials, billed annually); **$4.49–$6.99/user/month** (Pass Professional, billed annually) | **Free forever** (Proton Pass Basic: up to 30 users, unlimited logins/notes/cards, 10 hide-my-email aliases/user, 1 device/user); **14-day free trial** for paid plans |
| **[NordPass Business](https://nordpass.com)** | Enterprise password and passkey manager utilizing XChaCha20 encryption, Data Breach Scanner, company-wide password policy enforcement, and Google Workspace/Entra ID/Okta SSO. | **$1.79–$1.99/user/month** (Teams, 10-user pack, billed annually/multi-year); **$3.59–$3.99/user/month** (Business, min 5 users, up to 250) | **14-day free trial** (no credit card required; full access to business tier features) |
| **[RoboForm for Business](https://roboform.com)** | Centralized enterprise password manager and form filler offering granular group permissions, Active Directory/Azure AD sync, emergency access, and audit reporting. | **$3.33/user/month** ($39.95/user/year, billed annually; volume discounts available) | **14-day free trial** (full access to Admin Center, SSO, SCIM, RBAC, and dark web monitoring) |
| **[Enpass Business](https://enpass.io)** | Offline-first enterprise password manager storing encrypted vaults directly inside your organization's own Microsoft 365, Google Workspace, Nextcloud, or S3 storage rather than vendor servers. | **$1.99–$2.99/user/month** (Standard Business, billed annually) | **14-day to 30-day free trial** (corporate/work email required; full access to admin console, M365/Google Workspace storage, and sharing) |



## Open-Source GitHub Projects



- **[Bitwarden (`bitwarden/server` & `bitwarden/clients`)](https://github.com)**  

  Flagship open-source, audited zero-knowledge password and passkey management suite offering full-featured web, desktop, mobile, browser extension, and CLI clients with enterprise organizations, collections, and SSO/SCIM.



- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com)**  

  Ultra-lightweight, community-maintained open-source Bitwarden-compatible server written in Rust—enabling organizations to self-host full Bitwarden organization vaults, collections, 2FA, and passkeys on minimal RAM.



- **[Passbolt (`passbolt/passbolt_api`)](https://github.com)**  

  Purpose-built open-source password manager for DevOps and agile teams utilizing OpenPGP end-to-end encryption, granular folder/group sharing, browser extensions, mobile apps, and CLI/REST APIs.



- **[Psono (`psono/psono-server`)](https://github.com)**  

  Enterprise-grade open-source password manager built in Python and React featuring multi-layered NaCl/AES-256-GCM cryptography, LDAP/SAML/OIDC SSO, SCIM provisioning, and fine-grained sharing policies.



- **[KeePassXC (`keepassxreboot/keepassxc`)](https://github.com)**  

  Battle-tested, cross-platform open-source offline desktop password manager written in C++ using the open KDBX4 database format, YubiKey hardware challenge-response, SSH agent integration, and browser autofill.



- **[Padloc (`padloc/padloc`)](https://github.com)**  

  Modern, sleek open-source password and data manager written in TypeScript featuring zero-knowledge PBKDF2/AES-GCM encryption, shared team vaults, and cross-platform web/desktop/mobile apps.



- **[Buttercup (`buttercup/buttercup-desktop`)](https://github.com)**  

  Free, open-source cross-platform password manager written in TypeScript/Node.js storing encrypted archives directly on WebDAV, Nextcloud, Dropbox, Google Drive, or local filesystems.



- **[KeeWeb (`keeweb/keeweb`)](https://github.com)**  

  Modern, self-hostable open-source web and desktop password manager 100% compatible with KeePass (`.kdbx`) files, supporting offline mode, YubiKey, and WebDAV/Nextcloud cloud sync.



- **[Nextcloud Passwords (`marius-wieschollek/passwords`)](https://github.com)**  

  Feature-rich open-source password manager integrated natively into Nextcloud Hub offering end-to-end encryption, shared team folders, breach detection, and mobile/browser extensions.



- **[SysPass (`sysPass/sysPass`)](https://github.com)**  

  Multi-user open-source credential management platform designed for IT operations and sysadmin teams featuring AES-256 encryption, LDAP/AD authentication, granular ACLs, and full audit logs.



- **[TeamPass (`nilsteampassnet/TeamPass`)](https://github.com)**  

  Collaborative open-source password manager engineered for IT teams to organize shared infrastructure credentials into hierarchical role-based folders with LDAP/AD integration.



- **[Pass (`zx2c4/password-store` - The Standard Unix Password Manager)](https://zx2c4.com)**  

  Minimalist, Unix-philosophy open-source CLI password manager storing each credential as a GPG-encrypted file inside a Git-versioned directory for effortless team key-sharing and auditability.



- **[gopass (`gopasspw/gopass`)](https://github.com)**  

  Modern, cross-platform open-source team password manager written in Go (compatible with `pass`) adding multi-store Git sync, age/GPG encryption, TOTP, and browser integration for engineering teams.



- **[KeePassDX (`Kunzisoft/KeePassDX`) & Strongbox / KeePassium](https://github.com)**  

  Leading open-source Android and iOS mobile password and passkey managers supporting `.kdbx` vaults, biometric unlock, hardware YubiKey NFC/USB, and native OS autofill.



- **[Infisical (`Infisical/infisical`)](https://github.com)**  

  Comprehensive open-source secrets management and `.env` synchronization platform bridging human team credentials with machine API keys, dynamic database secrets, and Kubernetes/CI-CD pipelines.



- **[OpenBao (`openbao/openbao`)](https://github.com)**  

  Linux Foundation open-source fork of HashiCorp Vault providing enterprise secrets management, dynamic short-lived credentials, PKI certificates, and encryption-as-a-service.



- **[Teleport (`gravitational/teleport`)](https://github.com)**  

  Open-source Zero-Trust Infrastructure Access and Privileged Access Management (PAM) platform eliminating shared static server/database passwords in favor of short-lived identity certificates.



- **[Authentik (`goauthentik/authentik`) & Keycloak (`keycloak/keycloak`)](https://github.com)**  

  Open-source Identity Providers (IdPs) supplying SSO (OIDC/SAML), WebAuthn passkeys, and automated SCIM user provisioning/deprovisioning to enterprise password vaults.



- **[2FAuth (`Bubka/2FAuth`)](https://github.com)**  

  Self-hosted open-source web application for managing and securely sharing Two-Factor Authentication (TOTP/HOTP) codes across team members without passing around physical phones.



- **[YubiKey Manager / `libfido2` (`Yubico/libfido2`)](https://github.com)**
