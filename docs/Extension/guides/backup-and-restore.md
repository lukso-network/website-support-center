---
sidebar_label: '🔏 Backup and Restore'
sidebar_position: 3
description: 'Extension Support: Backup and Restore'
---

# Backup and Restore

<div class="video-container">
<iframe width="560" height="315" src="https://www.youtube.com/embed/hyXIKU66cvc?si=maJqk5iY8N9uLY9B" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

The Backup and Restore feature of the Universal Profiles Browser Extension allows users to export **all of their UPs** to a backup file (optionally protected by password) so they can be restored later.

:::info Available Recovery Options

Other safe options to restore your Universal Profile:

- Setting another wallet as a recovery controller, known as [third-party wallet recovery](../../universalprofilecloud/Recovery/set-wallet-recovery.md)
- Saving the main controller private key from the Browser Extension settings ([**Advanced Feature**](./create-backup.md))

See [Recovery Methods](./create-backup.md) for all options. Email-based (2FA) recovery has been [discontinued](./create-backup.md#legacy-2fa-recovery).

:::

## Accessing Backup and Restore

Navigate to the extension settings and locate the Backup and Restore section.

<div style={{display: 'flex', gap: '10px', justifyContent: 'center', alignItems: 'flex-start', flexWrap: 'wrap'}}>
  <img src="/img/extension/backup-and-restore/up-settings.png" alt="Extension Settings" style={{maxHeight: '500px', width: 'auto', maxWidth: '45%', minWidth: '280px', objectFit: 'contain'}} />
  <img src="/img/extension/backup-and-restore/bnr section.png" alt="Backup and Restore Section" style={{maxHeight: '500px', width: 'auto', maxWidth: '45%', minWidth: '280px', objectFit: 'contain'}} />
</div>

## Backup Profiles

This feature lets you back up **all Universal Profiles (UPs)** currently loaded in your browser extension, for both _LUKSO Mainnet and Testnet_.

<div style={{display: 'flex', justifyContent: 'center', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/backup-profiles.png" alt="Select Profiles" style={{maxHeight: '500px', width: 'auto'}} />
</div>

When backing up your Universal Profiles, you have two options:

- **Backup with password protection:** This option encrypts your main controller private keys in the backup file, adding an extra security for your UPs.
- **Backup without password protection:** This option is less secure, as your main controller private keys are exposed in the file since they are not encrypted.

### a. Backup with Protection (Recommended)

Choose to back up with password protection for enhanced security.

<div style={{display: 'flex', gap: '10px', justifyContent: 'center', alignItems: 'flex-start', flexWrap: 'wrap', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/backup-w-password.png" alt="Backup with Password Option" style={{maxHeight: '500px', width: 'auto', maxWidth: '45%', minWidth: '280px', objectFit: 'contain'}} />
  <img src="/img/extension/backup-and-restore/backup-w-password-form.png" alt="Enter Password" style={{maxHeight: '500px', width: 'auto', maxWidth: '45%', minWidth: '280px', objectFit: 'contain'}} />
</div>

Enter a strong password and a hint to help you remember this password.

:::warning Utilizing the Hint

Make sure to add a useful hint for yourself to remember your password. It is not possible to restore your UPs if you have added a password and forgot it.

:::

### b. Backup without Protection

Alternatively, you can create a backup without password protection (not recommended for security reasons).

<div style={{display: 'flex', justifyContent: 'center', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/backup-wout-password.png" alt="Backup without Password" style={{maxHeight: '500px', width: 'auto'}} />
</div>

:::warning Storing the file

Save your backup file securely. Make sure to **remember your password** as it will be required for restoring your UPs.

:::

<div style={{display: 'flex', justifyContent: 'center'}}>
  <img src="/img/extension/backup-and-restore/backup-save-pw.png" alt="Save Backup" style={{maxHeight: '500px', width: 'auto'}} />
</div>

## Restoring Backup

Follow these steps to start restoring your UPs using the backup file:

1. click the **Restore backup** option.

<div style={{display: 'flex', gap: '10px', justifyContent: 'center', alignItems: 'flex-start', flexWrap: 'wrap', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/restore-profiles.png" alt="Restore Profiles Section" style={{maxHeight: '500px', width: 'auto', maxWidth: '400px', objectFit: 'contain'}} />
</div>

2. Select your backup file:
<div style={{display: 'flex', gap: '10px', justifyContent: 'center', alignItems: 'flex-start', flexWrap: 'wrap', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/restore-upload-file.png" alt="Upload Backup File" style={{maxHeight: '500px', width: 'auto', maxWidth: '400px', objectFit: 'contain'}} />
</div>

3. Enter your password if your backup file is password-protected. The **Hint** might be helpful!

<div style={{display: 'flex', justifyContent: 'center', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/restore-hint.png" alt="Restore Hint" style={{maxHeight: '500px', width: 'auto'}} />
</div>

4. Confirm the list of UPs you are about to restore and click **Restore**. Once the process finishes, you'll see a confirmation message.

<div style={{display: 'flex', gap: '10px', justifyContent: 'center', alignItems: 'flex-start', flexWrap: 'wrap', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/restore-confirm1.png" alt="Restore Confirmation 1" style={{maxHeight: '500px', width: 'auto', maxWidth: '22%', minWidth: '200px', objectFit: 'contain'}} />
  <img src="/img/extension/backup-and-restore/restore-confirm2.png" alt="Restore Confirmation 2" style={{maxHeight: '500px', width: 'auto', maxWidth: '22%', minWidth: '200px', objectFit: 'contain'}} />
  <img src="/img/extension/backup-and-restore/restore-confirm3.png" alt="Restore Confirmation 3" style={{maxHeight: '500px', width: 'auto', maxWidth: '22%', minWidth: '200px', objectFit: 'contain'}} />
  <img src="/img/extension/backup-and-restore/restore-confirm4.png" alt="Restore Confirmation 4" style={{maxHeight: '500px', width: 'auto', maxWidth: '22%', minWidth: '200px', objectFit: 'contain'}} />
</div>

---

Congratulations, you have just restored all your missing UPs in your Universal Profiles Browser Extension!

<div style={{display: 'flex', justifyContent: 'center', paddingBottom: '24px'}}>
  <img src="/img/extension/backup-and-restore/restore-success.png" alt="Restore Success" style={{maxHeight: '500px', width: 'auto'}} />
</div>
