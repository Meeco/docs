# Trust Lists

A **trust list** is a signed list of certificates that a scheme operator publishes, such as a national ETSI trusted list or an ISO VICAL of mdoc issuers. When you add one, the Dashboard checks that the list is signed by the signer you pin, and adds its certificates to **Certificates** › **Trusted**. They are trusted like trust anchors you import yourself, as long as the list is enabled and up to date. The Dashboard fetches the list again on a schedule, so its certificates stay current.

Select **Keys & Certificates** › **Trust lists**. Each row's ⋯ menu holds the actions for that list.

## Add a trust list

<p align="center">
<img src="/.gitbook/assets/WD-43-add-a-trust-list.gif" alt="How to add a trust list tutorial video." width="80%">
</p>

Pinning the signer is what makes a list trustworthy. A list signed by anyone else is refused, so always check the fingerprint against a source you trust, such as the scheme operator's website.

1. Select **Add trust list**.
2. Choose the **Type**: **ETSI trusted list**, **ETSI list of trusted lists**, **ISO VICAL** or **ISO RICAL**.
3. Choose the **Source**:
   - **URL**: enter the list's address. The list is fetched now and refreshed automatically.
   - **File**: upload the list. You upload new versions yourself.
   - **Paste**: paste the list's content.
4. Select **Read list**. A summary shows the list's type, sequence number, issue and next-update dates, and how many certificates it holds.
5. Under **Signer to pin**, choose **Signer** to pin the signer certificate, or **Issuer** to pin the certificate that issued it. Pin the issuer to keep trusting the list when the signer certificate is renewed.
6. Compare the fingerprint shown with the one the scheme operator publishes. Then select **I checked this fingerprint against what the scheme operator publishes.**
7. Enter a **Name**. It is filled in from the list's type code, for example `EUgeneric`, so replace it with a name your team will recognise.
8. Choose the **Refresh interval**.
9. Select **Add trust list**.

The list's details open, showing its version, its certificates, and its pinned signers.

A list of trusted lists, such as the EU list of trusted lists, also adds every list it points to and keeps them up to date. You reach those lists from its details, under **Lists it points to**.

## Refresh a trust list and view its certificates

<p align="center">
<img src="/.gitbook/assets/WD-44-refresh-a-trust-list-and-view-its-certificates.gif" alt="How to refresh a trust list and view its certificates tutorial video." width="80%">
</p>

Lists fetched from a URL are refreshed on their interval, and again when their next update is due. The **Status** column shows **Up to date**, **Overdue**, **Not loaded**, **Failed** or **Disabled**.

To fetch the latest version now:

1. Open the list's ⋯ menu and select **Refresh now**.

A message says whether the list changed (**Trust list loaded: … added, … removed**) or not (**Trust list unchanged**).

To see the certificates a list added:

1. Select the list to open its details.
2. Under **Certificates**, select **View … certificates**.

The **Trusted** tab of **Certificates** opens, showing only that list's certificates. Select **Show all** to see every trusted certificate again.

In the list's details you can also change **Refresh automatically** and the **Refresh interval**, or turn off **Trust its certificates**, which keeps them listed but stops trusting them. For a list you upload yourself, select **Upload version** to load a new version.

## Delete a trust list

<p align="center">
<img src="/.gitbook/assets/WD-45-delete-a-trust-list.gif" alt="How to delete a trust list tutorial video." width="80%">
</p>

Deleting a list deletes every certificate it added, and they are no longer trusted. Deleting a list of trusted lists also deletes the lists it points to. To stop trusting a list for a while instead, open it and turn off **Trust its certificates**.

1. Open the list's ⋯ menu and select **Delete**.
2. Enter the confirmation code shown in the dialog.
3. Select **Delete**.
