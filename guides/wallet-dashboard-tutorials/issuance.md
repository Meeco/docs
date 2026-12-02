# Issuance

Build your own credentials when the [catalog](quick-setup.md) does not have what you need. A credential needs a **schema**, which lists the claims it holds, and a **credential template**, which sets how it is issued.

## Create a credential schema

> 🎬 **Video WD-06 · Create a credential schema.** Coming soon.

1. Select **Credentials** › **Credential Schemas**.
2. Select **Create schema**.
3. Enter a **Schema Name** and add the claims the credential holds.
4. Select **Create schema**.

To change or remove a schema, open its ⋯ menu and select **Edit** or **Delete**.

## Create a credential template

> 🎬 **Video WD-07 · Create a credential template.** Coming soon.

1. Select **Credentials** › **Credential Templates**.
2. Select **Create template**.
3. Enter a **Name**, then choose the **Schema** and **Format**.
4. Under **Validity**, set when the credential is valid from and when it expires.
5. Optional: turn on **Revocable** so you can revoke credentials later.
6. Optional: under **Styling**, set colours, a logo, and a background image. The preview updates as you go.
7. Select **Create Template**.

Your systems issue credentials from the template through the Wallet API. See [Issue Credentials](../api-guides/credentials/issue-credentials.md). To try it first, use [Test Issue](quick-setup.md#issue-a-test-credential).

## View issued credentials

> 🎬 **Video WD-08 · View issued credentials.** Coming soon.

1. Select **Credentials** › **View Credentials**.
2. Open a credential's ⋯ menu and select **View details**.

The details show the credential ID, format, date issued, and claims. Claims appear only if the deployment stores issued credentials.

For the detail behind each field, see [Credential Schemas](../api-guides/credentials/credential-schemas.md) and [Credential Templates](../api-guides/credentials/credential-templates.md).
