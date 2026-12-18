# Templates, Certificates and Records

This page covers what administrators maintain in SVX Wallet for their readers: the requests readers can make, the issuers they trust, the certificates that identify them, and the records they upload.

Readers fetch templates and trust anchors when they start and every four hours after that. Operators can fetch trust anchors immediately with *Settings › Trusted issuers › Refresh from svx-wallet*.

## Verification templates

Each verification template of type **ISO 18013-5 Device Request** appears as a request on every connected reader's Requests tab. Other template types are not shown on readers.

### Create a Device Request template

1. Open *Credentials › Verification Templates* and select **Create template**.
2. Enter a **Template Name** and a **Purpose**. The name is what operators see on the reader, so make it describe the check, for example *Age check – over 18*.
3. Open the **JSON Editor (Advanced)** tab, and under *Select a template type* choose **ISO 18013-5 Device Request**.
4. Edit the request. For each document type, list the data elements to request under their namespace. The value of each element says whether the reader may keep it (*intent to retain*):

```json
[
  {
    "items_request": {
      "doctype": "org.iso.18013.5.1.mDL",
      "namespaces": {
        "org.iso.18013.5.1": {
          "given_name": true,
          "family_name": true,
          "age_over_18": false
        }
      }
    }
  }
]
```

5. Save the template.

Readers pick the new template up on their next refresh. For the rest of the Verification Templates page, see [Verification Templates](../wallet-dashboard-tutorials/verification/verification-templates.md).

> **Note**
> Only elements marked `true` are kept in the record on the reader. The holder's wallet shows the holder which elements the reader intends to keep, and request only what the check needs.

### Change or remove a template

Edits reach readers on their next refresh. Deleting a template removes it from readers on their next refresh. Deleting cannot be undone; records already made with the template are kept.

## Trust anchors

The reader trusts a credential only if its issuer chains to a trust anchor in SVX Wallet. These are the IACA (Issuing Authority Certificate Authority) certificates of the issuers you accept.

### Upload a trust anchor

1. Open *Keys & Certificates › Certificates* and select the **Trusted** tab.
2. Select **Import certificate**.
3. Choose type **Trust anchor**, paste the issuer's IACA certificate in PEM format, and optionally give it a **Label**.
4. Import.

To stop readers trusting an issuer, select **Disable** on its certificate; **Enable** restores it. Select **Delete** to remove it altogether. Either way, readers stop trusting it on their next refresh.


### Trust lists

To trust every issuer on a published list rather than uploading each certificate, open *Trust lists* and select **Add trust list**, choosing **ISO VICAL**. The certificates on the list become trust anchors with source *Trust list* and are sent to readers with the others.

### On the reader

*Settings › Trusted issuers* on the reader lists the certificates it downloaded from SVX Wallet. If the list is empty, the reader says so and every result fails *Issuer trusted*. If the last refresh failed, the reader shows the cached list and why the refresh failed.

Operators can also import an IACA certificate or VICAL directly on the device; these are listed under *Manually imported* and are not shared with other readers.

## Reader authentication

When a reader asks a holder's wallet for data, it signs the request with a certificate issued by the Wallet's Reader CA (see [Setting up SVX Wallet](setting-up-svx-wallet.md#3-issue-the-reader-ca-certificate)). The holder's wallet uses that certificate to show the holder which organisation is asking, and may release more or less data depending on it.

Each reader holds one certificate and uses it for every request:

- **Renewal is automatic.** Once the certificate is two thirds of the way through its validity, the reader gets a new one the next time it is online, and keeps using the old one until the new one arrives. The validity is set by the server configuration (see [Choosing the certificate validity](setting-up-svx-wallet.md#choosing-the-certificate-validity)).
- **Revocation.** Certificates issued to readers are listed on the Reader CA's card under *Certificate Authorities › Issued*, where they can be revoked. Revocations are published on the Reader CA's revocation list, and only wallets that check that list refuse a revoked certificate. A reader checks its own certificate against that list when it starts and every four hours, and gets a new certificate if it has been revoked.
- **Disconnecting does not revoke.** Disconnecting a reader stops it renewing, but the certificate it holds stays valid until it expires. If a reader is lost or stolen, disconnect it **and** revoke its certificate.
- **A new Reader CA certificate.** Before the Reader CA certificate expires, issue a new one. Holders' wallets must trust the new certificate before it replaces the old one. Readers notice the change on their next check and get a certificate from the new one.

On the reader, *Settings › Reader authentication* should be set to **Use a key certified by svx-wallet**. **Don't use reader authentication** sends unsigned requests, which holders' wallets cannot attribute to your organisation. The same screen shows until when the current certificate is valid; **Renew certificate** gets a new one immediately, for example after a revocation or before a long period offline. If the renewal fails, the current certificate stays in use.

## Uploaded records

Every verification a reader completes is uploaded to SVX Wallet and appears under *Credentials › Verification Requests*, with the reader's name beneath the request name. Use the **Reader** filter to see one reader's records.

<p align="center">
<img src="/.gitbook/assets/SR_15_Verification_requests_from_readers.png" alt="Verification Requests, with the reader's name under each request uploaded by a reader." width="700">
</p>

| Status | Meaning |
|---|---|
| **Completed** | The credential passed every check. |
| **Failed** | At least one check failed, or the operator rejected the result on the reader. |
| **Pending** | The holder did not answer before the request expired. Uploaded only when the reader has *Upload requests that got no answer* turned on. |

Open a record to see its history and select the response to see the verification results and the claims received. Only claims the template marked for retention are included.

Records outlive the reader that made them. Disconnecting a reader keeps its records; deleting a disconnected reader keeps them too, but they no longer show its name.

### Records that have not arrived

A reader uploads every 15 minutes while it is online, and immediately when an operator taps **Sync**. If a record is missing from the dashboard:

1. On the reader, check *Records*: the record shows *Queued* until it is uploaded.
2. Check the reader is online (no *Offline* pill) and still connected (*Settings › Reader connection*).
3. Check the reader's retention window under *Settings › Transaction records*. A record older than the window is deleted from the device whether or not it was uploaded.
