# Settings

Runtime settings control how your deployment behaves. They are stored in the deployment's database, so you change them here rather than in its configuration file. They are grouped into namespaces:

| Namespace | What it covers |
| --- | --- |
| **System** | System-wide settings, such as how administrators sign in to the Dashboard and the credential catalog. |
| **Issuer** | How credentials are issued: branding shown to wallets, issuance rules, and credential metadata. |
| **Verifier** | How credentials are verified: which issuers you trust and the rules for requests. |
| **Wallets** | Which issuers and verifiers the deployment's wallets trust. |
| **Bridge** | Connections to identity providers through a bridge. |

Select **Administration** › **Settings**.

## Change settings

> 🎬 **Video WD-33 · Change runtime settings.** Coming soon.

1. Choose a namespace.
2. Change the values.
3. Select **Save**.

If someone else saved the same namespace while you were editing, the Dashboard tells you before it overwrites their changes.

## Reset settings to default

> 🎬 **Video WD-34 · Reset settings to default.** Coming soon.

Resetting removes all your changes to one namespace and goes back to the deployment's defaults. Use it if a change has caused a problem and you are not sure which one.

1. Choose a namespace.
2. Select **Reset to default**.
3. Select **Reset** to confirm.

For what each setting does, see [Configuration](../../api-guides/wallet/configuration.md).
