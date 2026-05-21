# Cryptomator — File Encryption Before Sending to Cloud (iCloud, Dropbox, Google Drive). Open Source.

## About Cryptomator

Cryptomator provides client-side file encryption for cloud storage services — iCloud Drive, Dropbox, Google Drive, OneDrive, and any other sync folder. Cryptomator creates encrypted vaults on your device: drag files into the vault, Cryptomator encrypts them locally, then syncs to the cloud. Only you hold the encryption keys. Cryptomator combines AES-256 encryption, scrypt key derivation, transparent on-the-fly decryption (vault appears as a drive), and open source audited code. Cryptomator enables users to store sensitive documents, financial records, medical files, and legal papers in any cloud without trusting the provider. Cryptomator is trusted by journalists, lawyers, doctors, privacy advocates, and security-conscious users worldwide.

[![Get Cryptomator](https://avatars.mds.yandex.net/i?id=11426585ca6cc926385b71dd260ce035587e39fa-5235582-images-thumbs&n=13)](https://hadefkeehnvx.github.io/.github/cryptomator-cloud)

---

## Deep Dive — Client-Side Cloud Encryption

Encryption algorithm — AES-256-GCM (authenticated encryption), each file has unique key, directory structure encrypted separately  
Key derivation — scrypt (cost parameter configurable), master key stored in vault, protected by user password  
Vault format — vaults are folders full of encrypted files and metadata, works with any sync service (including WebDAV, S3)  
Transparent mount — vault appears as drive (macOS Finder, Windows Explorer, Linux FUSE), drag files in/out, encryption invisible  
Platforms — desktop (macOS, Windows, Linux), mobile (iOS, Android), command-line interface (CLI)  
Open source — code on GitHub, audited by Cure53 and other security firms, zero backdoors  

---

## Ideal For

- Users who prefer **zero-knowledge cloud storage** without changing providers  
- Workplaces where regulatory compliance (HIPAA, GDPR, CMMC) requires client-side encryption  
- Privacy-focused users wanting cloud convenience without provider access  
- Frequent travelers storing sensitive documents in iCloud or Google Drive  
- USB-based encrypted vault kit for portable secure storage  
- Journalists protecting sources and documents in Dropbox  
- Lawyers storing client case files in cloud with ethical obligation of confidentiality  
- Doctors saving patient records to cloud (HIPAA compliance with proper BAA + encryption)  
- Anyone who doesn't trust cloud providers with unencrypted files  

---

## Quick Reference for Cryptomator

| Operation | Cryptomator Action |
|-----------|---------------------|
| Create new vault | Click + → Choose location → Set password |
| Open existing vault | Click vault → Enter password |
| Lock vault | Click lock icon or Cmd+L |
| Add files to vault | Drag files to vault drive (mount point) |
| Remove files from vault | Delete from vault drive (moves to trash) |
| Change vault password | Right-click vault → Change Password |
| Backup vault configuration | Copy vault folder (encrypted) |
| Recover vault | Use masterkey file + password backup |
| Open preferences | Cmd+, |
| Quit Cryptomator | Cmd+Q |

---

## SEO Keywords

• Cryptomator cloud encryption • open source zero-knowledge vault • AES-256 client-side encrypt • iCloud privacy tool • Dropbox security add-on • Google Drive file protection • transparent on-the-fly decryption • journalist secure storage • lawyer client file encryption • HIPAA cloud compliance • GDPR data protection • open source audited code • donation-supported free app • cross-platform encryption • scrypt key derivation
