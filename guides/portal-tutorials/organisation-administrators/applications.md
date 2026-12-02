# Applications

An application gives one of your services its own client ID and client secret, so it can call the [Platform API](../../../openapi-docs/svx-api/README.md) for your organisation without a person signing in. It uses the OAuth 2.0 client credentials grant.

To issue or verify credentials, a service needs an API key from the Wallet Dashboard instead. See [API Keys](../../wallet-dashboard-tutorials/administration/api-keys.md).

Select **Applications** in the left rail. Each row's ⋯ menu holds the actions for that application.

## Create an application

> 🎬 **Video OA-30 · Create an application.** Coming soon.

1. Select **Create application**.
2. Enter a name and, optionally, a description.
3. Select **Create application**.

## View and edit an application

> 🎬 **Video OA-31 · View and edit an application.** Coming soon.

1. Open the application's ⋯ menu and select **View**.
2. Copy the **Client ID** and **Client Secret** for your developers. Select the eye icon to reveal the secret.
3. To change the name or description, select **Edit**, then **Update**.

Share the client secret only with the people who run the service.

## Delete an application

> 🎬 **Video OA-32 · Delete an application.** Coming soon.

1. Open the application's ⋯ menu and select **Delete**.
2. Confirm.

Services using it stop working at once. You cannot undo this.

## Deploy the Organisation Wallet

> 🎬 **Video OA-41 · Deploy the Organisation Wallet.** Coming soon.

Where your tenancy offers it, you can deploy a wallet for your organisation from the Portal. It is set up in the background and appears in your applications.

1. Select **Applications**, then **Deploy Wallet** under **Quick actions**. You can also start from the dashboard.
2. Select **Deploy wallet**.

When it is live, open it to start issuing and verifying credentials in the [Wallet Dashboard](../../wallet-dashboard-tutorials/README.md). Its page shows the **Wallet URL** and the integration credentials your developers need.
