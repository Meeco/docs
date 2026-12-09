# Sign In and Navigation

Your deployment uses one of two ways to sign in. Your administrator will tell you which.

- **Passkeys.** You sign in with your device instead of a password, for example with Windows Hello, a PIN, or a security key. You set up the passkey once, from an invitation link.
- **Your organisation's identity provider.** You sign in with the same account you use for other work systems.

## Set up your passkey

<p align="center">
<img src="/.gitbook/assets/WD-01-accept-an-invitation-and-set-up-a-passkey.gif" alt="How to accept an invitation and set up a passkey tutorial video." width="80%">
</p>

Another administrator sends you a one-time invitation link. The passkey is saved on the device you use to open it, so open the link on the computer or security key you will sign in with.

1. Open the invitation link. The **Set up your passkey** page opens.
2. Select **Set up passkey** and follow your browser's prompts.

When the passkey is saved, the **Sign in** page opens. You are not signed in yet. Sign in with your new passkey, see [Sign in](#sign-in).

If the link has expired or was already used, ask your administrator for a new one. See [Accounts](../administration/accounts.md).

## Sign in

<p align="center">
<img src="/.gitbook/assets/WD-02-sign-in-to-the-wallet-dashboard.gif" alt="How to sign in to the Wallet Dashboard tutorial video." width="80%">
</p>

1. Open `/dashboard` on your deployment, for example `https://wallet.example.com/dashboard`.
2. Select **Sign in with passkey**, or sign in with your identity provider account.

To log out, select your initials at the top right, then select **Log out**.

## Find your way around

<p align="center">
<img src="/.gitbook/assets/WD-35-explore-the-dashboard-home-page.gif" alt="How to explore the dashboard home page tutorial video." width="80%">
</p>

After you sign in, the **Dashboard** home page opens. It shows:

- under **Last 30 days**, how many SVX Verify sessions were created (**Sessions Created**), succeeded (**Sessions Verified**), are still waiting (**Sessions Pending**), and failed (**Sessions Failed**),
- **Recent Verifications**, with the date, name, status, and type of each verification request. Select a row to see its details,
- **Active Verify Sessions**, the SVX Verify sessions still in progress, and
- **Connected Readers**, the in-person reader devices connected to your deployment. Select **View all** to open **Readers**. This panel appears only when reader connections are turned on.

The four counts cover SVX Verify sessions only. Other verification requests, such as those from **Test Verify**, appear under **Recent Verifications** but not in the counts.

The menu on the left holds everything else:

| Section | What you do there |
| --- | --- |
| **Dashboard** | See SVX Verify activity, recent verifications, and connected readers. |
| **Credentials** | Install ready-made credentials from the **Catalog** ([Quick Setup](quick-setup.md)). Build **Credential Schemas** and **Credential Templates**, and see what you issued in **View Credentials** ([Issuance](../issuance/README.md)). Build **Verification Templates**, and see **Verification Requests** and results ([Verification](../verification/README.md)). |
| **SVX Verify** | Set up the hosted identity verification flow in **Settings**. A marker shows on **Settings** while setup is incomplete. Shown only when SVX Verify is turned on. See [SVX Verify](../svx-verify/README.md). |
| **Keys & Certificates** | Manage signing **Keys** and their **Certificates**, the **Trust lists** and **Registration certificates** you rely on, certificate **Profiles**, your **Certificate Authorities**, and certificate **Requests**. A marker shows on **Requests** when one waits for your approval. See [Keys & Certificates](../keys-and-certificates/README.md). |
| **Administration** | Manage **API Keys**, **Readers**, and **Accounts**, see who changed what in the **Audit Log**, check **Webhook Deliveries**, and change **Settings**. **Accounts** appears only when your deployment uses passkey sign-in. See [Administration](../administration/README.md). |
| **Test** | Try issuance and verification with a wallet app. Shown only when test endpoints are turned on. See [Quick Setup](quick-setup.md). |
| **Devtools** | Open these docs (**Documentation**), the API reference (**API Documentation**), or the SVX **Helpdesk**. Each opens in a new tab. **API Documentation** appears only when the API reference is turned on. |

Some items appear only when your deployment turns them on, so your menu may be shorter.
