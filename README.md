![Awesome Enterprise Password Manager Banner](assets/banner.svg)

# 🔐 Awesome Enterprise Password Manager

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://makeapullrequest.com)
[![Focus](https://img.shields.io/badge/Focus-Zero--Knowledge%20%26%20PAM-blue?style=flat-square)](#)
[![Updated](https://img.shields.io/badge/Updated-December%202026-informational?style=flat-square)](#)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Curated List of SaaS/Commercial Enterprise Password Managers & Open-Source Self-Hosted Vaults**  
*Focused on Zero-Knowledge Team Password Vaults, Passkey & WebAuthn Management, Shared Credential Governance, Privileged Access Management (PAM), Secrets Management, SSO/SCIM Provisioning & Hardware Security Key Integration*

This repository tracks the top **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Password Management (EPM)**. These zero-knowledge vaults, browser/mobile clients, and team credential platforms protect organizational logins, API keys, TOTP 2FA seeds, SSH keys, and passkeys—offering SAML/OIDC SSO, SCIM user provisioning, role-based shared collections, dark-web breach auditing, emergency recovery, and automated offboarding revocation for CISOs, IT administrators, SecOps engineers, and DevOps teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#%EF%B8%8F-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Password Management (EPM)** market is valued at approximately **$2.9 billion to $4.5 billion in 2026** (growing at ~20%–22% CAGR), with enterprise deployments accounting for over 60% of total spending due to cyber-insurance mandates, remote/hybrid work, and passkey adoption. The sector is **moderately concentrated with a competitive, fragmented fringe**: a core group of pure-play leaders (such as 1Password, Bitwarden, Keeper, LastPass, and Dashlane) and major IAM/HRIS platforms (such as Rippling, Okta, and Microsoft Entra) command the majority of enterprise contracts, while specialized open-source and privacy-focused tools serve self-hosted and developer-centric niches.

---

## 🏢 SaaS/Hosted Platforms

| Product | Description | Company Size (Valuation / Revenue) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Rippling RPass (Password Manager)](https://rippling.com)** | HRIS-connected enterprise password manager automatically provisioning, sharing, and revoking team credentials, 2FA tokens, and passkeys based on employee role, department, and onboarding/offboarding status. | **$16.8B valuation** (~$1B+ ARR) | Starts at **$8/user/month** for Rippling Unity (core workforce platform) + **$8/user/month** for IAM/IT add-on (plus base monthly fee) | **14-day free trial** for Rippling IT module (full access); no permanent free tier (6 months free for eligible venture-backed startups) |
| **[1Password Business](https://1password.com)** | Industry-leading enterprise password and passkey manager featuring Watchtower security alerts, SSO/SCIM provisioning, Secrets Automation, Travel Mode, and granular vault permissions. | **$6.8B valuation** ($500M+ ARR) | **$19.95/month** flat (Teams Starter Pack, up to 10 users, billed annually); **$8.99/user/month** (Business, billed annually) | **14-day free trial** (no credit card required; full access to chosen tier features for all trial seats) |
| **[NordPass Business](https://nordpass.com)** | Enterprise password and passkey manager utilizing XChaCha20 encryption, Data Breach Scanner, company-wide password policy enforcement, and Google Workspace/Entra ID/Okta SSO. | **$3.0B valuation** ($770M+ parent revenue, Nord Security) | **$1.79–$1.99/user/month** (Teams, 10-user pack, billed annually/multi-year); **$3.59–$3.99/user/month** (Business, min 5 users, up to 250) | **14-day free trial** (no credit card required; full access to business tier features) |
| **[Keeper Security (Keeper Enterprise)](https://keepersecurity.com)** | Zero-trust, zero-knowledge enterprise password, passkey, and Privileged Access Management (PAM) platform featuring BreachWatch, RBAC enforcement, and Secrets Manager. | **~$225M ARR** (private, growth-equity backed) | Starts around **$6/user/month** (Enterprise baseline, billed annually) | **14-day free trial** (no credit card required; unlimited user invitations and full access to RBAC, SSO/SCIM, and vaulting) |
| **[LastPass Business](https://lastpass.com)** | Cloud password management and SSO solution providing centralized admin policies, shared team folders, dark-web credential monitoring, and federated directory integration. | **~$90M–$200M est. revenue** ($4.3B historical peak valuation) | **$4.00–$4.25/user/month** (Teams, up to 50 users, billed annually); **$7.00/user/month** (Business, unlimited users, billed annually) | **14-day free trial** (no credit card required; typically up to 10 test licenses with full tier functionality) |
| **[Proton Pass for Business](https://proton.me)** | End-to-end encrypted enterprise password and email-alias manager built by Proton under Swiss privacy laws with shared vaults, passkey support, and Sentinel threat protection. | **~$338M–$473M est. valuation** ($110M+ parent ARR, Proton AG) | **$1.99–$4.99/user/month** (Pass Essentials, billed annually); **$4.49–$6.99/user/month** (Pass Professional, billed annually) | **Free forever** (Proton Pass Basic: up to 30 users, unlimited logins/notes/cards, 10 hide-my-email aliases/user, 1 device/user); **14-day free trial** for paid plans |
| **[Bitwarden Enterprise](https://bitwarden.com)** | Open-source-backed cloud enterprise password and secrets manager delivering end-to-end AES-256 encryption, SSO/SCIM integration, event audit logs, Bitwarden Secrets Manager, and flexible cloud/self-hosted deployment. | **~$500M est. valuation** (~$83M ARR) | **$6/user/month** (billed annually) or **$7/user/month** (billed monthly) | **14-day free trial** (full access to Enterprise features for provisioned seats; cancel anytime before 14 days) |
| **[Dashlane Business](https://dashlane.com)** | Zero-knowledge enterprise credential management platform offering real-time phishing alerts, dark-web monitoring, Confidential SSO, SCIM directory sync, and Password Health scoring. | **~$65M–$113M est. revenue** ($210M+ total VC funding) | **$4/user/month** (Omnix Credential Protection, billed annually); **$8/user/month** (Omnix Password Management, billed annually) | **14-day free trial** (no credit card required; full access to Admin Console and vaulting; VPN restricted) |
| **[Enpass Business](https://enpass.io)** | Offline-first enterprise password manager storing encrypted vaults directly inside your organization's own Microsoft 365, Google Workspace, Nextcloud, or S3 storage rather than vendor servers. | **~$10M–$17M est. valuation** (~$3M–$10M ARR) | **$1.99–$2.99/user/month** (Standard Business, billed annually) | **14-day to 30-day free trial** (corporate/work email required; full access to admin console, M365/Google Workspace storage, and sharing) |
| **[RoboForm for Business](https://roboform.com)** | Centralized enterprise password manager and form filler offering granular group permissions, Active Directory/Azure AD sync, emergency access, and audit reporting. | **<$5M est. revenue** (bootstrapped, privately held) | **$3.33/user/month** ($39.95/user/year, billed annually; volume discounts available) | **14-day free trial** (full access to Admin Center, SSO, SCIM, RBAC, and dark web monitoring) |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com/dani-garcia/vaultwarden)** [![GitHub_Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers)  
  Ultra-lightweight, community-maintained open-source Bitwarden-compatible server written in Rust—enabling organizations to self-host full Bitwarden organization vaults, collections, 2FA, and passkeys on minimal RAM.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) platform providing SSO (OIDC/SAML), WebAuthn passkeys, and centralized user federation for enterprise password vaults.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source end-to-end encrypted secrets management platform for DevOps and engineering teams to sync API keys, database credentials, and environment variables across infrastructure.

- **[KeePassXC (`keepassxreboot/keepassxc`)](https://github.com/keepassxreboot/keepassxc)** [![GitHub_Stars](https://img.shields.io/github/stars/keepassxreboot/keepassxc?style=social&color=white)](https://github.com/keepassxreboot/keepassxc/stargazers)  
  Battle-tested, cross-platform open-source offline desktop password manager written in C++ using the open KDBX4 database format, YubiKey hardware challenge-response, SSH agent integration, and browser autofill.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Open-source Identity Provider (IdP) supplying SSO (OIDC/SAML), WebAuthn passkeys, and automated SCIM user provisioning/deprovisioning to enterprise password vaults.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source Zero-Trust Infrastructure Access and Privileged Access Management (PAM) platform eliminating shared static server/database passwords in favor of short-lived identity certificates.

- **[Bitwarden Server (`bitwarden/server`)](https://github.com/bitwarden/server)** [![GitHub_Stars](https://img.shields.io/github/stars/bitwarden/server?style=social&color=white)](https://github.com/bitwarden/server/stargazers)  
  Flagship open-source, audited zero-knowledge password and passkey management server supporting enterprise organizations, collections, SSO/SCIM, and full self-hosting.

- **[KeeWeb (`keeweb/keeweb`)](https://github.com/keeweb/keeweb)** [![GitHub_Stars](https://img.shields.io/github/stars/keeweb/keeweb?style=social&color=white)](https://github.com/keeweb/keeweb/stargazers)  
  Modern, self-hostable open-source web and desktop password manager 100% compatible with KeePass (`.kdbx`) files, supporting offline mode, YubiKey, and WebDAV/Nextcloud cloud sync.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source secrets management and encryption-as-a-service platform (community fork of HashiCorp Vault) for enterprise infrastructure credentials.

- **[gopass (`gopasspw/gopass`)](https://github.com/gopasspw/gopass)** [![GitHub_Stars](https://img.shields.io/github/stars/gopasspw/gopass?style=social&color=white)](https://github.com/gopasspw/gopass/stargazers)  
  The slightly more awesome standard Unix password manager for teams—built in Go on top of Git and GPG/age encryption for CLI-first engineering organizations.

- **[Passbolt (`passbolt/passbolt_api`)](https://github.com/passbolt/passbolt_api)** [![GitHub_Stars](https://img.shields.io/github/stars/passbolt/passbolt_api?style=social&color=white)](https://github.com/passbolt/passbolt_api/stargazers)  
  Purpose-built open-source password manager for DevOps and agile teams utilizing OpenPGP end-to-end encryption, granular folder/group sharing, browser extensions, mobile apps, and CLI/REST APIs.

- **[2FAuth (`Bubka/2FAuth`)](https://github.com/Bubka/2FAuth)** [![GitHub_Stars](https://img.shields.io/github/stars/Bubka/2FAuth?style=social&color=white)](https://github.com/Bubka/2FAuth/stargazers)  
  Self-hosted open-source web application for managing and securely sharing Two-Factor Authentication (TOTP/HOTP) codes across team members without passing around physical phones.

- **[Buttercup (`buttercup/buttercup-desktop`)](https://github.com/buttercup/buttercup-desktop)** [![GitHub_Stars](https://img.shields.io/github/stars/buttercup/buttercup-desktop?style=social&color=white)](https://github.com/buttercup/buttercup-desktop/stargazers)  
  Free, open-source cross-platform password manager written in TypeScript/Node.js storing encrypted archives directly on WebDAV, Nextcloud, Dropbox, Google Drive, or local filesystems.

- **[Padloc (`padloc/padloc`)](https://github.com/padloc/padloc)** [![GitHub_Stars](https://img.shields.io/github/stars/padloc/padloc?style=social&color=white)](https://github.com/padloc/padloc/stargazers)  
  Modern, sleek open-source password and data manager written in TypeScript featuring zero-knowledge PBKDF2/AES-GCM encryption, shared team vaults, and cross-platform web/desktop/mobile apps.

- **[libfido2 (`Yubico/libfido2`)](https://github.com/Yubico/libfido2)** [![GitHub_Stars](https://img.shields.io/github/stars/Yubico/libfido2?style=social&color=white)](https://github.com/Yubico/libfido2/stargazers)  
  Open-source library and CLI tooling by Yubico providing FIDO2/WebAuthn hardware security key communication over USB/NFC for enterprise passkey authentication.

- **[Nextcloud Passwords (`marius-wieschollek/passwords`)](https://github.com/marius-wieschollek/passwords)** [![GitHub_Stars](https://img.shields.io/github/stars/marius-wieschollek/passwords?style=social&color=white)](https://github.com/marius-wieschollek/passwords/stargazers)  
  Full-featured open-source password manager app for Nextcloud featuring end-to-end encryption, folder sharing, security audits, and browser extensions.

- **[Psono (`psono/psono-server`)](https://github.com/psono/psono-server)** [![GitHub_Stars](https://img.shields.io/github/stars/psono/psono-server?style=social&color=white)](https://github.com/psono/psono-server/stargazers)  
  Enterprise-grade open-source password manager built in Python and React featuring multi-layered NaCl/AES-256-GCM cryptography, LDAP/SAML/OIDC SSO, SCIM provisioning, and fine-grained sharing policies.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in `README.md` with accurate pricing, valuation/revenue, or GitHub Stars_Badge.
3. Open a Pull Request!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Password-Manager&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Password-Manager&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Enterprise Password Manager**! If you found this curated list helpful, please consider giving it a ⭐ **star**, **forking** it, or **sharing** it with your security and DevOps teams.

If you'd like to support ongoing maintenance and curation, you can [☕ Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007).

## ⚠️ Disclaimer

All pricing, valuation, and revenue figures are based on publicly available sources as of December 2026 and are subject to change. Always verify directly with the respective vendor before making procurement decisions.
