# Credential Schemas

A credential schema is the list of claims a credential holds, and what kind of value each claim takes. Many templates can share one schema, for example a template per format.

Select **Credentials** › **Credential Schemas**. The list shows each schema's name, ID, version, and format. Each row's ⋯ menu holds the actions for that schema.

## Create a credential schema

> 🎬 **Video WD-06 · Create a credential schema.** Coming soon.

Think about what a verifier will need to check. Include those claims, and leave out personal details nobody needs.

1. Select **Create schema**.
2. Enter a **Schema Name**.
3. Add the claims the credential holds. The **Compatibility** section shows which formats the schema works with.
4. Select **Create schema**.

Next, create a [credential template](credential-templates.md) that uses it.

## View and edit a credential schema

> 🎬 **Video WD-07 · View and edit a credential schema.** Coming soon.

1. Open the schema's ⋯ menu and select **View** to see its details.
2. To change it, open the ⋯ menu and select **Edit**.
3. Make your changes and select **Save**.

## Delete a credential schema

> 🎬 **Video WD-08 · Delete a credential schema.** Coming soon.

1. Open the schema's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Credential Schemas](../../api-guides/credentials/credential-schemas.md).
