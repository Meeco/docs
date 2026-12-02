# Set Up Credentials

A credential needs a **schema** (the claims it holds) and a **credential template** (how it is issued: format, validity, and look). The catalog creates both for standard credentials in one step.

## Add a credential from the catalog

> 🎬 **Video WD-03 · Add a credential from the catalog.** Coming soon.

1. Select **Credentials** › **Catalog**.
2. Select a credential, for example **Age Verification**.
3. Choose a **Format** if offered. **IETF SD-JWT VC** works with no extra setup. **ISO mdoc** needs a certificate first. See [Administration](administration.md#manage-certificates).
4. Under **Install for**, select **Issuance**, **Verification**, or both.
5. Select **Install**.

The Dashboard creates the schema, the credential template, and any verification templates you chose.

## Create a credential schema

> 🎬 **Video WD-04 · Create a credential schema.** Coming soon.

1. Select **Credentials** › **Credential Schemas**.
2. Select **Create schema**.
3. Enter a **Schema Name** and add the claims the credential holds.
4. Select **Create schema**.

## Create a credential template

> 🎬 **Video WD-05 · Create a credential template.** Coming soon.

1. Select **Credentials** › **Credential Templates**.
2. Select **Create template**.
3. Enter a **Name**, then choose the **Schema** and **Format**.
4. Set when the credential is valid from and when it expires.
5. Optional: set colours, a logo, and a background image. The preview updates as you go.
6. Select **Create Template**.

For the detail behind each field, see [Credential Schemas](../api-guides/credentials/credential-schemas.md) and [Credential Templates](../api-guides/credentials/credential-templates.md).
