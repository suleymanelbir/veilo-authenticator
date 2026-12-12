<p align="center">
  <img src="docs/og.png" alt="Veilo Authenticator" width="100%">
</p>

<h1 align="center">Veilo Authenticator</h1>

<p align="center">
  <b>The code is on the screen. The key never is.</b><br>
  An offline two-factor authenticator for Android whose keys live in the phone's secure hardware.
</p>

<p align="center">
  <b>🇬🇧 English</b> · <a href="README.tr.md">🇹🇷 Türkçe</a>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.5.14-1E3A8A">
  <img alt="Android" src="https://img.shields.io/badge/Android-11%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Network" src="https://img.shields.io/badge/network-none-16A34A">
  <img alt="Status" src="https://img.shields.io/badge/Google%20Play-closed%20testing-F59E0B?logo=googleplay&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-blue">
</p>

<p align="center">
  <a href="https://auth.veilo.tr">Website</a> ·
  <a href="#-screens">Screens</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-how-your-keys-are-protected">Security</a> ·
  <a href="#-documentation">Documentation</a> ·
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 💡 Why another authenticator?

Most authenticator apps keep your 2FA secrets in ordinary app storage and sync them to a cloud account.
Veilo Authenticator takes the opposite approach:

| | Typical authenticator | **Veilo Authenticator** |
|---|---|---|
| Where the secret lives | App storage / cloud | **StrongBox or TEE secure hardware** |
| Internet access | Required for sync | **None** (the permission is removed from the app) |
| Account / sign-up | Often required | **None** |
| Copying the key off the phone | Possible | **Impossible** for device-bound accounts |
| Moving to a new phone | Via the vendor's cloud | **Encrypted QR chain** between the two phones, or an encrypted file |
| Opening the app | Optional lock | **Biometric or device PIN**, enforced by the Keystore |

---

## 📱 Screens

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/img/telefon-1-hesaplar-en.webp" width="220"><br><sub><b>Accounts</b><br>Tap to reveal, auto-hide, countdown</sub></td>
    <td align="center" width="33%"><img src="docs/img/telefon-2-giris-onayi.webp" width="220"><br><sub><b>Sign-in approval</b><br>Number matching (Enterprise edition)</sub></td>
    <td align="center" width="33%"><img src="docs/img/telefon-3-kurumsal-kayit.webp" width="220"><br><sub><b>Organisation enrolment</b><br>Veilo Gateway QR (Enterprise edition)</sub></td>
  </tr>
</table>

---

## ✨ Features

<table>
<tr><td width="50%" valign="top">

### 🔑 Codes
- **TOTP** (RFC 6238) and **HOTP** (RFC 4226)
- SHA-1 / SHA-256 / SHA-512, 6–8 digits, custom periods
- Add by scanning an `otpauth://` QR code or typing the secret
- Search, groups, pinned favourites
- Countdown turns amber → red before the code changes

</td><td width="50%" valign="top">

### 🛡️ Protection
- Secrets in **StrongBox / TEE**; the app shows which one per account
- Every key requires a **strong biometric or device credential** (Keystore-enforced)
- Copied codes are flagged sensitive and **cleared after 30 s**
- Locks when it leaves the screen; **screenshots and recording blocked**
- Warns on root, modified system or an attached debugger

</td></tr>
<tr><td valign="top">

### 🔄 Moving & backup
- **Phone-to-phone transfer** with an encrypted QR chain (P-256 ECDH + HKDF + AES-256-GCM); no cloud
- **Encrypted backup file** (Argon2id + AES-256-GCM)
- **Printable PDF** backup with QR codes
- Import from **Google Authenticator, Microsoft Authenticator, Aegis**

</td><td valign="top">

### 🏢 For organisations
- **MDM managed configuration:** force device-bound keys, disable export/import/transfer, block rooted devices
- **Enterprise edition** with Veilo Gateway: number-matching push approval, hardware key attestation, RADIUS/VPN, central enrolment and revocation
- Languages: **English, Turkish, Arabic**

</td></tr>
</table>

---

## 🔐 How your keys are protected

Each account chooses one of two storage modes:

```mermaid
flowchart TB
  QR["QR code / secret entry"] --> CHOICE{"Storage mode"}
  CHOICE -- "Bound to this device" --> HW["Imported into Android Keystore<br>as a non-exportable HMAC key<br>(StrongBox → TEE)"]
  HW --> CODE1["Code is computed inside<br>secure hardware"]
  CHOICE -- "Can be backed up" --> ENC["Secret encrypted with an<br>AES-256-GCM Keystore key"]
  ENC --> CODE2["Decrypted in memory only<br>while a code is computed"]
  ENC --> BK["Encrypted backup / QR transfer"]
  GATE["Biometric or device PIN<br>(within the last 2 minutes)"] -.-> HW
  GATE -.-> ENC
```

| Mode | Code computed in | Can be backed up or moved | Best for |
|---|---|---|---|
| **Bound to this device** | Secure hardware; the secret never returns to app memory | ❌ No, by design | Critical accounts (bank, e-mail, admin) |
| **Can be backed up** | App memory, briefly | ✅ Encrypted file or QR transfer | Everyday accounts |

**What it does not protect against** (honestly stated): phishing sites where you type the code yourself, a fully compromised (rooted/exploited) OS, the verifying server's own copy of the secret, and weak backup passphrases. Removing the device screen lock deletes all hardware keys.

<details>
<summary><b>Permissions</b></summary>

| Permission | Why |
|---|---|
| `CAMERA` | Scanning QR codes |
| ~~`INTERNET`~~ | **Removed** from the merged manifest of the public edition. Android cloud backup and device-to-device transfer are disabled too. |

Only the separate Enterprise edition has network access, to talk to the organisation's own Veilo Gateway.

</details>

---

## 📚 Documentation

| Document | Contents |
|---|---|
| 🛡️ [Security assessment](docs/SECURITY-ASSESSMENT.md) | Internal security review: architecture, threat model, attack surface, 11 security layers, findings (no critical / high) |
| 🔬 [Crypto design](docs/pentest/CRYPTO-DESIGN.md) | Key hierarchy, backup and transfer protocols |
| 🎯 [Pentest scope](docs/pentest/SCOPE.md) | Scope prepared for an independent penetration test |
| 🔁 [Reproducible builds](docs/REPRODUCIBLE-BUILDS.md) | How to verify that a release matches its source |
| 🏢 [Admin guide](docs/ADMIN-GUIDE.md) · [TR](docs/ADMIN-GUIDE.tr.md) | MDM managed configuration keys and policies |
| 🔒 [Privacy policy](https://auth.veilo.tr/privacy.html) · [Enterprise](https://auth.veilo.tr/privacy-enterprise.html) | No data collected; nothing leaves the phone |

> The source code of the public app is being reorganised and will be published in this repository again. This repository currently hosts the website (`docs/`, served at [auth.veilo.tr](https://auth.veilo.tr)) and the documentation.

---

## 🧱 Under the hood

| Area | Technology |
|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3 |
| Key storage | Android Keystore: StrongBox, TEE, `setUserAuthenticationParameters` |
| OTP core | Pure Kotlin/JVM module, tested against RFC 4226 / 6238 vectors |
| Backup | Argon2id + AES-256-GCM |
| Transfer | P-256 ECDH + HKDF-SHA-256 + AES-256-GCM over a QR chain |
| Minimum Android | 11 (API 30): first version where a Keystore key can require "strong biometric or device credential" |
| Target | API 36 |

```text
core/   Pure Kotlin: OTP algorithms, Base32, otpauth:// parsing, backup container + payload (unit-tested)
app/    Android app: security/ (Keystore, biometric prompt) · data/ (accounts, backup) · ui/ (Compose)
```

---

## 🗺️ Roadmap

| Version | Theme | Status |
|---|---|---|
| **v0.1** | Offline authenticator: OTP core, hardware keys, biometric gate, encrypted backup | ✅ Released |
| **v0.2** | Migration & polish: Google / Microsoft / Aegis import, PDF backup, Arabic, security report | ✅ Released |
| **v0.3** | Cloud-less sync: QR-chain transfer, encrypted metadata, reproducible builds | 🧪 Closed testing |
| **v0.4** | Enterprise foundation: MDM managed configuration, policy status | 🧪 In testing |
| **v0.5** | Enterprise connected: Veilo Gateway enrolment, attestation, number matching, RADIUS | 🧪 Verified on device |
| **v0.6** | Passkeys (FIDO2), iOS companion, view-only desktop companion | 📝 Planned |

Still open: independent third-party penetration test, Managed Google Play listing.

---

## 🧩 Part of the Veilo ecosystem

| Product | What it does |
|---|---|
| [**Veilo**](https://veilo.tr) | Self-hosted, end-to-end encrypted enterprise messaging |
| [**Voltbox**](https://volt.veilo.tr) | Zero-knowledge enterprise password and secrets vault |
| [**Veilo Gateway**](https://gateway.veilo.tr) | In-house MFA server: push approval, hardware keys, RADIUS/VPN |
| **Veilo Authenticator** | This app: personal, offline, free |

Veilo Enterprise and Veilo Gateway are commercial products.

---

## 🐞 Reporting a vulnerability

Please do not post vulnerability details in a public issue. Open an issue titled "Security contact request" without technical details, and a private channel will be provided. Include the app version, device model and Android version in your report.

## 📄 License

[Apache License 2.0](LICENSE)
