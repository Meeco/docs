# API Keys

An API key lets one of your systems call the Wallet API on its own, without a person signing in. For example, your website might use one to issue credentials or start verifications. Each key has a **client ID** and a **client secret**, which work like a username and password for that system.

Create a separate key for each system. That way you can delete one without affecting the others.

Select **Administration** › **API Keys**. Each row's ⋯ menu holds the actions for that key.

## Create an API key

> 🎬 **Video WD-27 · Create an API key.** Coming soon.

1. Select **New API key**.
2. Enter a **Name** that says which system will use it.
3. Select **Create API key**.
4. Copy the **Client ID** and **Client secret** and store them somewhere safe, such as your organisation's secrets manager.

The client secret is shown only once. If you lose it, delete the key and create a new one.

## View an API key

> 🎬 **Video WD-28 · View an API key.** Coming soon.

1. Open the key's ⋯ menu and select **View**.

The details show the name, client ID, and date created. The client secret is never shown again.

## Delete an API key

> 🎬 **Video WD-29 · Delete an API key.** Coming soon.

Delete a key when its system is retired, or straight away if its client secret may have leaked.

1. Open the key's ⋯ menu and select **Delete**.
2. Confirm.

Systems that use the key stop working at once. You cannot undo this.

For how a system uses the key, see [Using the Wallet API](../../api-guides/wallet/using-the-api.md).
