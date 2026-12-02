# Sign In and Navigation

Your deployment uses one of two ways to sign in. Your administrator will tell you which.

- **Passkeys.** You sign in with your device instead of a password, for example with Windows Hello, a PIN, or a security key. You set up the passkey once, from an invitation link.
- **Your organisation's identity provider.** You sign in with the same account you use for other work systems.

## Set up your passkey

> 🎬 **Video WD-01 · Accept an invitation and set up a passkey.** Coming soon.

Another administrator sends you a one-time invitation link. The passkey is saved on the device you use to open it, so open the link on the computer or security key you will sign in with.

1. Open the invitation link.
2. Select **Set up passkey** and follow your browser's prompts.

If the link has expired or was already used, ask your administrator for a new one. See [Accounts](../administration/accounts.md).

## Sign in

> 🎬 **Video WD-02 · Sign in to the Wallet Dashboard.** Coming soon.

1. Open `/dashboard` on your deployment, for example `https://wallet.example.com/dashboard`.
2. Select **Sign in with passkey**, or sign in with your identity provider account.

To log out, open the menu at the top right and select **Log out**.

## Find your way around

The **Dashboard** home page shows verification activity over the last 30 days and the most recent verifications. The menu holds everything else:

| Section | What you do there |
| --- | --- |
| **Dashboard** | See recent verification activity. |
| **Credentials** | Install ready-made credentials from the **Catalog** ([Quick Setup](quick-setup.md)). Build **Credential Schemas** and **Credential Templates**, and see what you issued in **View Credentials** ([Issuance](../issuance/README.md)). Build **Verification Templates**, and see **Verification Requests** and results ([Verification](../verification/README.md)). |
| **SVX Verify** | Set up the hosted identity verification flow. Shown only when SVX Verify is turned on. See [SVX Verify](../svx-verify/README.md). |
| **Administration** | Manage **Accounts**, **API Keys**, **Keys**, **Certificates**, and **Settings**. See [Administration](../administration/README.md). |
| **Test** | Try issuance and verification with a wallet app. Shown only when test endpoints are turned on. See [Quick Setup](quick-setup.md). |
| **Devtools** | Open these docs, the API reference, or the SVX Helpdesk. |

Some items appear only when your deployment turns them on, so your menu may be shorter.
