# Credential Templates

A credential template is the recipe your systems issue credentials from. It joins a schema to a format, and sets the rules for every credential issued from it: when it is valid, whether you can revoke it, and how it looks in the holder's wallet.

Select **Credentials** › **Credential Templates**. Each row's ⋯ menu holds the actions for that template. To install a ready-made template instead, select **Add from catalog**. See [Quick Setup](../getting-started/quick-setup.md).

## Create a credential template

<p align="center">
<img src="/.gitbook/assets/WD-09-create-a-credential-template.gif" alt="How to create a credential template tutorial video." width="80%">
</p>

A few choices are worth understanding before you start:

- **Format** comes from the schema you pick. **SD-JWT VC** lets holders share only some of a credential's claims. **mdoc** is the ISO format for mobile driver licences and similar credentials.
- **Validity.** A credential can be valid from the moment it is issued, from a set date, or a number of hours after issue. It can expire on a date, after a number of hours, or never. mdoc credentials must expire, and cannot outlast your signing certificate.
- **Revocable.** A revocable credential gets an entry on a status list, so you can cancel it later and verifiers will see that it is no longer valid. Verifiers can only check the status once your StatusListKey has a certificate. See [Keys and Certificates](../administration/keys-and-certificates.md).

1. Select **Create template**.
2. Under **Basic Information**, enter a **Name** and choose the **Schema**. The format shows under the schema.
3. Under **Format Configuration**, fill in the format's settings. For SD-JWT VC, enter the **VCT (Verifiable Credential Type)**, a URL-like identifier for this kind of credential, for example `https://credentials.example.com/customer-card`. The **Disclosure Frame** lists which claims a holder can share on their own; the default makes every claim selectively disclosable.
4. **Revocable** is on by default. Clear it if you will never need to cancel credentials from this template.
5. Under **Validity**, set **Valid from** and **Expires**.
6. Optional: under **Styling**, set the **Text Color** and **Background Color**, tick **Display a logo** to upload a logo, and upload a background image. The **Credential preview** shows how it will look.
7. Select **Create Template**.

## View and edit a credential template

<p align="center">
<img src="/.gitbook/assets/WD-10-view-and-edit-a-credential-template.gif" alt="How to view and edit a credential template tutorial video." width="80%">
</p>

Changes apply to credentials you issue from now on. Credentials already issued keep the settings they were issued with.

1. Open the template's ⋯ menu and select **View**.
2. To change it, select **Edit template** in the details, or open the ⋯ menu and select **Edit**.
3. Make your changes and select **Save**.

## Delete a credential template

<p align="center">
<img src="/.gitbook/assets/WD-11-delete-a-credential-template.gif" alt="How to delete a credential template tutorial video." width="80%">
</p>

After you delete a template, your systems can no longer issue credentials from it.

1. Open the template's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Credential Templates](../../api-guides/credentials/credential-templates.md).
