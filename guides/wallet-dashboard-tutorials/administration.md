# Administration

The **Administration** section manages who can use the Dashboard, how services connect, and how the deployment behaves.

## Invite an administrator

> 🎬 **Video WD-11 · Invite an administrator.** Coming soon.

Shown only when the deployment uses passkey sign-in.

1. Select **Administration** › **Accounts**.
2. Select **New invitation** and enter a display name.
3. Select **Copy link** and send it to the new administrator.

The link is shown only once and expires. Pending invitations and active administrators are on separate tabs, where you can revoke or remove them.

## Create an API key

> 🎬 **Video WD-12 · Create an API key.** Coming soon.

An API key gives a service a client ID and client secret for the Wallet API.

1. Select **Administration** › **API Keys**.
2. Select **New API key** and enter a name.
3. Copy the client ID and client secret and store them somewhere safe.

## Manage certificates

> 🎬 **Video WD-13 · Import and activate a certificate.** Coming soon.

Certificates bind your keys to an identity, and are needed to issue ISO mdoc credentials.

1. Select **Administration** › **Certificates**.
2. Import the signed certificate.
3. Activate it.

See [Certificates](../api-guides/certificates/certificates.md) for how to get one signed.

## Change settings

> 🎬 **Video WD-14 · Change runtime settings.** Coming soon.

1. Select **Administration** › **Settings**.
2. Choose a namespace: **System**, **Issuer**, **Verifier**, **Wallets**, or **Bridge**.
3. Change the values and select **Save**.

See [Configuration](../api-guides/wallet/configuration.md) for what each setting does.
