# Verification Templates

A verification template says which credentials you will accept, which of their claims you need, and why you are asking. The holder sees the **Purpose** in their wallet app before they decide to share, so write it in plain language.

Ask for as little as you can. A wallet can share single claims, so ask only for the ones you need to make your decision.

Select **Credentials** › **Verification Templates**. Each row's ⋯ menu holds the actions for that template.

## Create a verification template

> 🎬 **Video WD-14 · Create a verification template.** Coming soon.

1. Select **Create template**.
2. Enter a **Template Name**. Use letters, numbers, hyphens, and underscores, with no spaces.
3. Enter a **Purpose**, for example "To confirm you are over 18".
4. In the **Basic Editor**, choose the credential and the claims to request.
5. Select **Create**.

The **JSON Editor (Advanced)** tab shows the template as a query and lets you write it directly. Use it for requests the basic editor cannot express. Templates can be written as an OpenID4VP DCQL query, a DIF Presentation Exchange definition, or an ISO 18013-5 device request.

## Add a verification template from the catalog

> 🎬 **Video WD-15 · Add a verification template from the catalog.** Coming soon.

The catalog has ready-made presets for standard credentials, such as **Age over 18**.

1. Select **Add from catalog**.
2. Choose the credential and one or more presets.
3. Select **Install**.

## View, edit, and duplicate a verification template

> 🎬 **Video WD-16 · View, edit, and duplicate a verification template.** Coming soon.

**Duplicate** is the quickest way to make a variation, such as the same request with one more claim.

1. Open the template's ⋯ menu and select **View** to see the credentials and claims it requests.
2. To change it, select **Edit**, make your changes, and select **Save**.
3. To start a new template from this one, select **Duplicate**.

## Delete a verification template

> 🎬 **Video WD-17 · Delete a verification template.** Coming soon.

1. Open the template's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Verification Templates](../../api-guides/credentials/verification-templates.md).
