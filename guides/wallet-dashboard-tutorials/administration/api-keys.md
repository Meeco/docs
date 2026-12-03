# API Keys

An API key lets one of your systems call the Wallet API on its own, without a person signing in. For example, your website might use one to issue credentials or start verifications. Each key has a **client ID** and a **client secret**, which work like a username and password for that system.

Create a separate key for each system. That way you can delete one without affecting the others.

Select **Administration** › **API Keys**. Each row's ⋯ menu holds the actions for that key.

## Create an API key

<p align="center">
<img src="/.gitbook/assets/WD-27-create-an-api-key.gif" alt="How to create an API key tutorial video." width="80%">
</p>

1. Select **New API key**.
2. Enter a **Name** that says which system will use it. Names must be unique and up to 100 characters.
3. Select **Create API key**.
4. Select the copy icon beside the **Client ID** and the **Client secret**, and store them somewhere safe, such as your organisation's secrets manager.
5. Select **Done**.

The client secret is shown only once. If you lose it, delete the key and create a new one.

## View an API key

<p align="center">
<img src="/.gitbook/assets/WD-28-view-an-api-key.gif" alt="How to view an API key tutorial video." width="80%">
</p>

1. Open the key's ⋯ menu and select **View**.

The details show the name, client ID, and date created. The client secret is never shown again.

## Delete an API key

<p align="center">
<img src="/.gitbook/assets/WD-29-delete-an-api-key.gif" alt="How to delete an API key tutorial video." width="80%">
</p>

Delete a key when its system is retired, or straight away if its client secret may have leaked.

1. Open the key's ⋯ menu and select **Delete**.
2. Type the confirmation code shown in the dialog, then select **Delete**.

Systems that use the key stop working at once. You cannot undo this.

For how a system uses the key, see [Using the Wallet API](../../api-guides/wallet/using-the-api.md).
