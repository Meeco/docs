# Manage Organisations

An organisation is a participant in your tenancy that issues credentials, verifies them, or both. Each one has its own administrators, its own applications, and, where your tenancy offers it, its own wallet.

Select **Organizations** in the left rail. The sub-menu has two lists:

- **All organizations**: organisations that are active.
- **Archived**: organisations that have been switched off. You can reinstate them.

Each row's ⋯ menu holds the actions for that organisation.

## Create an Organisation

<p align="center">
<img src="/.gitbook/assets/TA_06_Create_an_Organisation.gif" alt="Video: create an Organisation." width="80%">
</p>

The organisation's name, URL, and logo are shown to holders when they receive credentials from it, so use the name people know it by.

1. Select **Add Organization**.
2. Enter the **Organization name**.
3. Optional: enter the **Organization URL**, usually the organisation's website.
4. Optional: add a logo. Drop a JPG, PNG, or GIF on the **Logo** box, or select **browse files**. A square image works best.
5. Select **Create organization**.

Creating the organisation is step 1 of 2. Nobody can manage it until it has an administrator, so the confirmation offers **Invite administrator** straight away. You can also select **Open organization** to look at it, or **Add another** to create the next one. See [Manage Organisation Administrators](manage-organisation-administrators.md).

## View and edit an Organisation

<p align="center">
<img src="/.gitbook/assets/TA_23_View_and_edit_Organisation.gif" alt="Video: view and edit an Organisation." width="80%">
</p>

The details page shows the organisation's name, URL, ID, logo, the date it was created, whether its wallet is deployed, and how many administrators it has.

1. Open the organisation's ⋯ menu and select **View details**.
2. Select **Edit**.
3. Change the name, URL, or logo.
4. Select **Update**.

The organisation ID cannot be changed. SVX creates it with the organisation, and developers use it to connect their systems.

## Archive an Organisation

<p align="center">
<img src="/.gitbook/assets/TA_24_Archive_Organisation.gif" alt="Video: archive an Organisation." width="80%">
</p>

Archive an organisation when it should stop using SVX. Archiving switches off everything that belongs to it:

- Its administrators lose access.
- Its credential and verification templates, issued and revoked credentials, verification requests and responses, and connections are archived with it.

Nothing is deleted. Because archiving has a wide effect, the Portal asks you to type a confirmation code first.

1. Under **All organizations**, open the organisation's ⋯ menu and select **Archive**.
2. Type the confirmation code shown in the dialog.
3. Select **Confirm and archive**.

The organisation moves to **Archived**.

## Reinstate an Organisation

<p align="center">
<img src="/.gitbook/assets/TA_25_Reinstate_Organisation.gif" alt="Video: reinstate an Organisation." width="80%">
</p>

Reinstating brings an archived organisation back exactly as it was.

1. Select **Archived**.
2. Open the organisation's ⋯ menu and select **Reinstate**.
3. Confirm.

Its templates, credentials, verification requests, and connections are restored, and its administrators get their access back. The organisation moves back to **All organizations**.
