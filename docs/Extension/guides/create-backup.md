---
sidebar_label: '📥 Recovery Methods'
sidebar_position: 2
description: 'Extension Support: Recovery Methods'
---

# Recovery Methods

If you need to enhance the security of your Universal Profile or recover access to the Universal Profile Browser Extension, there are several methods available:

- **Backup and Restore (Recommended)**: The recommended way to back up your profiles is the [Backup and Restore](./backup-and-restore.md) feature in the extension settings, which exports **all of your UPs** to a password-protected backup file that can be restored later.
- **3rd Party Wallet Recovery**: You can give recovery rights to another blockchain account or controller on [my.universalprofile.cloud](https://my.universalprofile.cloud/). This blockchain account then gains permissions to add additional controllers if access to an old extension is lost. Wallet recovery can also be used if you want to regain access to your Universal Profile using the revealed private key of the profile's extension controller.
- **QR Import**: You can import any Universal Profile address into your extension. The import process will create a new local controller. Before it can be used, the new controller needs to be added to the Universal Profile by one of your existing controllers with sufficient permissions. Within the new extension, you will receive a QR code of a transaction that can be scanned or copied. When this QR code is received and the related transaction executed by an existing extension, this new controller will gain permissions on the Universal Profile.
- **Export Main Controller Private Key (Advanced)**: You can export the main controller private key from the settings of the Browser Extension. Make sure to export the text into a file and store it safe. This controller private key will allow anyone to regain access to the UP, based on the controller's permissions.

:::tip

To reduce the risk of losing access, keep a **password-protected [backup file](./backup-and-restore.md)** and optionally set up **[Wallet Recovery](../../universalprofilecloud/Recovery/set-wallet-recovery.md)**.

:::

:::danger Securing Controllers

Due to the nature of [backups and recovery](../controllers.md#what-happens-during-imports-and-recovery), the **controllers of an extension will not be carried over when you recover a profile**. If you [fund the extension's controllers](./fund-controller.md) to pay for your transactions, please **always back up their related private key** in the settings screen. Otherwise, you won't be able to [get your controller funds back](./get-controller-funds.md).

:::

## Email-based (2FA) Recovery: Discontinued {#legacy-2fa-recovery}

The email-based recovery service on [my.universalprofile.cloud](https://my.universalprofile.cloud/) was switched off after a security incident on 18 November 2026 and is being decommissioned. You can no longer use it to recover a profile. If you lost access to your Universal Profile, email support@lukso.network from the address you used for recovery, and the team will review your case. Full details are in the [post-mortem](https://medium.com/lukso/post-mortem-security-incident-in-the-email-based-recovery-system-029f6f241e2b).

## Frequently Asked Questions

### Are legacy 2FA backups secured in a decentralized manner?

No. The discontinued 2FA recovery system for Universal Profiles on [my.universalprofile.cloud](https://my.universalprofile.cloud/) was operated by LUKSO and combined Web2 and Web3 security measures. A recovery controller is added to the Universal Profile with [minimal permissions](../controllers.md) to add a new controller address, and its key is stored and secured by LUKSO. The UP Recovery service can only add a new controller after the user approves with their authenticator code and email login. During recovery, a new controller key is generated in the user's local browser extension. After the 2FA approval, the UP Recovery service builds a transaction that adds this controller to the Universal Profile, executes it from the recovery controller and sends it through the LUKSO Transaction Relay Service.

### Is there a fully decentralized backup method?

For a backup that does not depend on any LUKSO service, keep a password-protected [backup file](./backup-and-restore.md) and optionally add a recovery controller through the [Wallet Recovery Setup](../../universalprofilecloud/Recovery/set-wallet-recovery.md). You can also restore your Universal Profile by [recovering from a private key](../../universalprofilecloud/Recovery/wallet-recovery.md).
