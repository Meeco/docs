# Credential Schemas

A credential schema is the list of claims a credential holds, and what kind of value each claim takes. Many templates can share one schema.

Select **Credentials** › **Credential Schemas**. The list shows each schema's name, ID, format, and the date it was authored. Each row's ⋯ menu holds the actions for that schema.

## Create a credential schema

<p align="center">
<img src="/.gitbook/assets/WD-06-create-a-credential-schema.gif" alt="How to create a credential schema tutorial video." width="80%">
</p>

Think about what a verifier will need to check. Include those claims, and leave out personal details nobody needs.

1. Select **Create schema**.
2. Enter a **Schema Name** of up to 50 characters and choose the **Target Format**. You can't change the format later.
3. Under **Schema Definition**, list the claims as a JSON Schema. The editor starts from the example in **Quick-start Template**. Pick another template, or replace the example with your own claims, then edit the `properties` and `required` lists.
4. Check the line under the editor. It says whether the schema works with the format you chose. While the JSON has a syntax error, it asks you to fix the syntax first.
5. Select **Create schema**. It is available once the line reads **Schema matches the selected format**.

Next, create a [credential template](credential-templates.md) that uses it.

## View and edit a credential schema

<p align="center">
<img src="/.gitbook/assets/WD-07-view-and-edit-a-credential-schema.gif" alt="How to view and edit a credential schema tutorial video." width="80%">
</p>

You can change a schema's name and definition. The format stays as it was created.

1. Open the schema's ⋯ menu and select **View** to see its details.
2. To change it, select **Edit** in the details, or open the ⋯ menu and select **Edit**.
3. Make your changes and select **Save**.

## Delete a credential schema

<p align="center">
<img src="/.gitbook/assets/WD-08-delete-a-credential-schema.gif" alt="How to delete a credential schema tutorial video." width="80%">
</p>

1. Open the schema's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.

For the detail behind each field, see [Credential Schemas](../../api-guides/credentials/credential-schemas.md).
