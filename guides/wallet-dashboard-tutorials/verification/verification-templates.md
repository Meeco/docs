# Verification Templates

A verification template says which credentials you will accept, which of their claims you need, and why you are asking. The holder sees the **Purpose** in their wallet app before they decide to share, so write it in plain language.

Ask for as little as you can. A wallet can share single claims, so ask only for the ones you need to make your decision.

Select **Credentials** › **Verification Templates**. Each row's ⋯ menu holds the actions for that template.

## Create a verification template

<p align="center">
<img src="/.gitbook/assets/WD-14-create-a-verification-template.gif" alt="How to create a verification template tutorial video." width="80%">
</p>

A template asks for credentials made from your credential templates, so create or install one first.

1. Select **Create template**.
2. Enter a **Template Name**. The holder may see it, so use a name they will recognise.
3. Enter a **Purpose**, for example "To confirm you are over 18". It is optional, but the holder may see it, so fill it in.
4. In the **Basic Editor**, pick a **Credential type** (one of your credential templates), then turn on the **Required Attributes** you need. Select **Add required credentials** to ask for another credential.
5. Optionally, under **Registration certificate**, pick the verifier registration certificate that wallets receive with requests from this template. Only active certificates are listed. Leave it at **None** to send none. See [Registration Certificates](../keys-and-certificates/registration-certificates.md).
6. Select **Create**.

If you later deactivate the linked registration certificate, it stays selected with a warning, and requests are sent without it.

The **JSON Editor (Advanced)** tab shows the template as a query and lets you write it directly. Use it for requests the basic editor cannot express. Templates can be written as an OpenID4VP DCQL query, a DIF Presentation Exchange v2 definition, or an ISO 18013-5 device request.

## Add a verification template from the catalog

<p align="center">
<img src="/.gitbook/assets/WD-15-add-a-verification-template-from-the-catalog.gif" alt="How to add a verification template from the catalog tutorial video." width="80%">
</p>

The catalog has ready-made presets for standard credentials, such as **Age over 18**.

1. Select **Add from catalog**. The **Catalog** page opens.
2. Select the credential, for example **Photo ID**, and choose a **Format**.
3. Under **Verification templates**, keep ticked only the presets you want. New presets start ticked. Untick **Issuance** if you only want to verify.
4. Optionally, change the **Name**. It names the schema, the credential template, and the new verification templates.
5. Select **Install**.

Each preset becomes a template named after the credential and the preset, for example *Photo ID – Age over 18*.

## View, edit, and duplicate a verification template

<p align="center">
<img src="/.gitbook/assets/WD-16-view-edit-and-duplicate-a-verification-template.gif" alt="How to view, edit, and duplicate a verification template tutorial video." width="80%">
</p>

**Duplicate** is the quickest way to make a variation, such as the same request with one more claim.

1. Open the template's ⋯ menu and select **View** to see the credentials and claims it requests.
2. To change it, select **Edit**. The template opens in the JSON editor; switch to **Basic Editor** to change claims with switches. Make your changes and select **Save**.
3. To start a new template from this one, select **Duplicate**, give the copy a new **Template Name**, make your changes, and select **Create**. Template names must be unique.

## Delete a verification template

<p align="center">
<img src="/.gitbook/assets/WD-17-delete-a-verification-template.gif" alt="How to delete a verification template tutorial video." width="80%">
</p>

1. Open the template's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Verification Templates](../../api-guides/credentials/verification-templates.md).
