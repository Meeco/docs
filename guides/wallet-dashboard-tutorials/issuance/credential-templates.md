# Credential Templates

A credential template is the recipe your systems issue credentials from. It joins a schema to a format, and sets the rules for every credential issued from it: when it is valid, whether you can revoke it, and how it looks in the holder's wallet.

Select **Credentials** › **Credential Templates**. Each row's ⋯ menu holds the actions for that template.

## Create a credential template

> 🎬 **Video WD-09 · Create a credential template.** Coming soon.

A few choices are worth understanding before you start:

- **Format.** **SD-JWT VC** lets holders share only some of a credential's claims. **mdoc** is the ISO format for mobile driver licences and similar credentials.
- **Validity.** A credential can be valid from the moment it is issued or from a set date, and can expire on a date, after a number of hours, or never. mdoc credentials must expire, and cannot outlast your signing certificate.
- **Revocable.** A revocable credential gets an entry on a status list, so you can cancel it later and verifiers will see that it is no longer valid. Verifiers can only check the status once your StatusListKey has a certificate. See [Keys and Certificates](../administration/keys-and-certificates.md).

1. Select **Create template**.
2. Under **Basic Information**, enter a **Name** and choose the **Schema**.
3. Under **Format Configuration**, choose the **Format** and fill in its settings.
4. Under **Validity**, set **Valid from** and **Expires**.
5. Optional: turn on **Revocable**.
6. Optional: under **Styling**, set the text and background colours, a logo, and a background image. The **Credential preview** shows how it will look.
7. Select **Create Template**.

## View and edit a credential template

> 🎬 **Video WD-10 · View and edit a credential template.** Coming soon.

Changes apply to credentials you issue from now on. Credentials already issued keep the settings they were issued with.

1. Open the template's ⋯ menu and select **View**.
2. To change it, open the ⋯ menu and select **Edit**.
3. Make your changes and select **Save**.

## Delete a credential template

> 🎬 **Video WD-11 · Delete a credential template.** Coming soon.

After you delete a template, your systems can no longer issue credentials from it.

1. Open the template's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Credential Templates](../../api-guides/credentials/credential-templates.md).
