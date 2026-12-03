# Applications

An application lets one of your organisation's systems connect to SVX on its own, without a person signing in. Each application has a **client ID** and a **client secret**, which work like a username and password for that system. The system exchanges them for a short-lived access token (the OAuth 2.0 client credentials grant), then calls the [Platform API](../../../openapi-docs/svx-api/README.md) for your organisation.

Applications connect to the Platform API, which manages your organisation and its administrators. To issue or verify credentials, a system needs an API key from the Wallet Dashboard instead. See [API Keys](../../wallet-dashboard-tutorials/administration/api-keys.md).

Create a separate application for each system. That way you can see which system is which, and delete one without affecting the others.

Select **Applications** in the left rail. Each row's ⋯ menu holds the actions for that application.

## Create an application

> 🎬 **Video OA-30 · Create an application.** Coming soon.

1. Select **Create application**.
2. Enter a name that says which system will use it.
3. Optional: enter a description. Everyone who manages the organisation's applications can see it.
4. Select **Create application**.

The application appears in the list with its client ID.

## View and edit an application

> 🎬 **Video OA-31 · View and edit an application.** Coming soon.

The application's page holds everything a developer needs to connect the system: the **Client ID**, **Client Secret**, **IDP Login URL**, **Audience**, **Platform URL**, **Tenant ID**, and **Organization ID**.

1. Open the application's ⋯ menu and select **View**.
2. Copy the values for your developers. The client secret is hidden until you select the eye icon.
3. To change the name or description, select **Edit**, then **Update**.

Treat the client secret like a password. Share it only with the people who run the system, and never put it in email or chat in plain text.

## Delete an application

> 🎬 **Video OA-32 · Delete an application.** Coming soon.

Delete an application when its system is retired, or if its client secret may have leaked. The system stops working as soon as you delete it.

1. Open the application's ⋯ menu and select **Delete**.
2. Confirm.

You cannot restore a deleted application. To reconnect the system, create a new application and give the developers its details.

## Deploy the Organisation Wallet

> 🎬 **Video OA-41 · Deploy the Organisation Wallet.** Coming soon.

Where your tenancy offers it, you can deploy a wallet for your organisation straight from the Portal. The wallet is what issues and verifies your organisation's credentials. SVX sets it up for you in the background: it generates the wallet's keys and turns on the standard formats and protocols, such as mdoc and SD-JWT VC.

1. Select **Applications**, then **Deploy Wallet** under **Quick actions**. You can also start from the dashboard.
2. Select **Deploy wallet**.

The wallet appears in your applications. It can take a few minutes to come online. Its page then shows:

- The **Wallet URL**, which opens the wallet's landing screen. Share this link with holders.
- The integration credentials your developers need to connect your systems to the wallet.

From there, use the [Wallet Dashboard](../../wallet-dashboard-tutorials/README.md) to set up and issue credentials.
