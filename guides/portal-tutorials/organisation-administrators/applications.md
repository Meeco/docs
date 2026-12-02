# Applications

An application gives one of your services its own client ID and client secret, so it can call the [Platform API](../../../openapi-docs/svx-api/README.md) for your organisation without a person signing in. It uses the OAuth 2.0 client credentials grant.

To issue or verify credentials, a service needs an API key from the Wallet Dashboard instead. See [Wallet Dashboard administration](../../wallet-dashboard-tutorials/administration.md).

## Create an application

> 🎬 **Video OA-30 · Create an application.** Coming soon.

1. Select **Devtools** › **Applications**.
2. Select **Create application**.
3. Enter a name and, optionally, a description.
4. Select **Create application**.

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
