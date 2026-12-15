# Settings

Runtime settings control how your deployment behaves. They are stored in the deployment's database, so you change them here rather than in its configuration file. They are grouped into namespaces:

| Namespace | What it covers |
| --- | --- |
| **System** | System-wide settings, such as how administrators sign in to the Dashboard, the credential catalog, and whether readers can connect. |
| **Issuer** | How credentials are issued: branding shown to wallets, issuance rules, and credential metadata. |
| **Verifier** | How credentials are verified: which issuers you trust, the rules for requests, and your SVX Verify setup. |
| **Wallets** | Which issuers and verifiers the deployment's wallets trust. |
| **Bridge** | Connections to identity providers through a bridge. |

Select **Administration** › **Settings**. The page opens on **System**.

## Change settings

<p align="center">
<img src="/.gitbook/assets/WD-33-change-runtime-settings.gif" alt="How to change runtime settings tutorial video." width="80%">
</p>

1. Choose a namespace on the left.
2. Change the values. Each namespace has a **Form view** and a **JSON view**; use **JSON view** for fields the form does not cover.
3. Select **Save**, or **Discard** to drop your changes.

After saving, the namespace shows its new revision number on the left. Some fields depend on others. When you turn one off, the form marks the fields that no longer apply.

If someone else saved the same namespace while you were editing, the Dashboard stops your save and offers to load their version. Your edits are not saved over theirs.

## Reset settings to default

<p align="center">
<img src="/.gitbook/assets/WD-34-reset-settings-to-default.gif" alt="How to reset settings to default tutorial video." width="80%">
</p>

Resetting removes all your changes to one namespace and goes back to the deployment's configuration file. Use it if a change has caused a problem and you are not sure which one.

Resetting **Verifier** also clears your SVX Verify setup: brand, legal links, identity providers, templates, and consent and session rules. It resets the rest of the verifier configuration too, such as trust settings and the Reader CA, which turns off reader certificate issuance.

1. Choose a namespace.
2. Select **Reset to default**. It is unavailable while the namespace is already on its defaults.
3. Type the confirmation code shown, then select **Reset**.

For how runtime settings relate to the deployment's configuration file, see [Configuration](../../api-guides/wallet/configuration.md).
