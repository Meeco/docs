# Keys and Certificates

Your deployment signs everything it issues with **keys** held in its key management service (KMS). Signing is what lets others check that a credential came from you and has not been changed.

A **certificate** links one of those keys to your organisation's identity, so others can trust the signature without knowing the key in advance. Some features need a certificate before they work:

- issuing **ISO mdoc** credentials needs one on the credential key, and
- letting verifiers check whether a credential was revoked needs one on the status list key.

Keys and certificates are in the **Keys & Certificates** group of the sidebar. The group's other pages, such as trust lists and certificate authorities, have their own tutorials in [Keys & Certificates](../keys-and-certificates/README.md).

## View keys

<p align="center">
<img src="/.gitbook/assets/WD-30-view-keys.gif" alt="How to view keys tutorial video." width="80%">
</p>

**Keys** lists the keys your deployment holds. Each one shows its name, type, purpose, certificate profile, renewal status, adapter, and how often it has been used. A key with an active certificate shows a **Certificate** badge. Keys are set in the deployment's configuration, so you can't add or delete them here. You can rotate a signing key and destroy its retired versions. See [Rotate a key](#rotate-a-key).

1. Select **Keys & Certificates** › **Keys**.
2. Select the key's row, or open its ⋯ menu and select **View**, to see its details.

The details show what the key is used for, its [certificate profile](../keys-and-certificates/certificate-profiles.md), its certificates, and its **Versions**. Each rotation keeps the old version, so what it signed can still be verified.

From the ⋯ menu you can also copy a key's public key as a JWKS, for example when a partner needs it. You can also start a certificate import for a key from its details (**Import certificate**).

## Rotate a key

<p align="center">
<img src="/.gitbook/assets/WD-37-rotate-a-key.gif" alt="How to rotate a key tutorial video." width="80%">
</p>

Rotating a signing key creates a new version of the key and a certificate for it. The current version keeps signing until the new certificate is activated. Then the new version takes over and the old one is retired. Retired versions are kept, so what they signed can still be verified.

1. Select **Keys & Certificates** › **Keys**.
2. Open the key's ⋯ menu and select **Rotate**. The **Rotate key** form opens with the key chosen and **Rotate key** switched on.
3. Choose the **Certificate authority**. **Self-signed** and **Internal CA** issue the certificate straight away. **External CA** creates a certificate signing request instead. See [Request a certificate from an external CA](#request-a-certificate-from-an-external-ca).
4. Under **Subject**, enter the **Common name (CN)**, and any other attributes you need, such as **Organization (O)** and **Country (C)**.
5. Under **Activation**, choose **Activate immediately** to switch to the new version now, or **Activate manually** to switch later.
6. Select **Issue**.

With **Activate immediately**, the new version starts signing straight away. Open the key to see both versions under **Versions**. The old one shows as **Retired**.

Some keys can't be rotated, because what they sign is checked only against the current key. Their **Rotate** item is disabled, and hovering over it shows why.

## Schedule or cancel key destruction

<p align="center">
<img src="/.gitbook/assets/WD-38-schedule-or-cancel-key-destruction.gif" alt="How to schedule or cancel key destruction tutorial video." width="80%">
</p>

A retired version of a signing key still holds its private key. When you no longer need it, schedule its destruction. It is destroyed when the pending window ends. Until then, you can cancel.

1. Select **Keys & Certificates** › **Keys**, and open the key.
2. Under **Versions**, select the retired version.
3. Select **Schedule destruction**.
4. Set the **Pending window (days)**, from 7 to 30 days.
5. Type the key name to confirm, and select **Schedule destruction**.

The version's details show **Destruction Scheduled For** with the date. To cancel, select **Cancel destruction** and confirm. The version stays retired.

Destruction can't be undone. After it, nothing can sign with that version again. Its public key and certificates are kept, so existing signatures can still be verified.

## Import a certificate

<p align="center">
<img src="/.gitbook/assets/WD-31-import-a-certificate.gif" alt="How to import a certificate tutorial video." width="80%">
</p>

**Certificates** has two tabs:

- **Managed** certificates belong to your signing keys. While one is active, it is included in what its key signs.
- **Trusted** certificates (trust anchors) belong to someone else. You accept credentials and requests issued under them. See [Manage trusted certificates](#manage-trusted-certificates).

To accept ISO mdoc credentials from an issuer, import its IACA certificate on the **Trusted** tab, or add the VICAL that lists it under [Trust lists](../keys-and-certificates/trust-lists.md).

To import a managed certificate:

1. Select **Keys & Certificates** › **Certificates**. The page opens on the **Managed** tab.
2. Select **Import certificate**.
3. Choose the **Signing key** the certificate belongs to. A key that already has an active certificate is marked **(has an active certificate)**.
4. Paste the whole chain into **Certificate** in PEM format, with the key's own certificate first. The form shows how many certificates it found.
5. Select **Import**.

The certificate's details open. A key's first certificate is active straight away. If the key already has an active certificate, the new one is imported inactive, so you can switch over when you are ready.

## Issue a certificate

<p align="center">
<img src="/.gitbook/assets/WD-39-issue-a-certificate.gif" alt="How to issue a certificate tutorial video." width="80%">
</p>

Issue a certificate for one of your signing keys from a certificate authority set up in your deployment's configuration.

1. Select **Keys & Certificates** › **Certificates**.
2. Select **Issue certificate**.
3. Choose the **Signing key**.
4. Choose the **Certificate authority**, for example **Self-signed**.
5. Under **Subject**, enter the **Common name (CN)**, and any other attributes you need.
6. Optionally, add **Subject alternative names**, one per line, such as `DNS:verify.example.com`.
7. Check the **Validity (days)**. The hint shows the maximum the authority and the key's certificate profile allow.
8. Under **Activation**, choose **Activate manually** to issue the certificate inactive, or **Activate immediately** to start using it now.
9. Select **Issue**.

The certificate's details open. A certificate issued with **Activate manually** shows as **Inactive**, and its request waits under **Pending requests** as **Issued, not activated**. Activate it there, or from the certificate's ⋯ menu, when you are ready.

A key can have only one open request at a time. If it already has one, the form says so. Complete or cancel that request first. Every request is recorded under [Certificate Requests](../keys-and-certificates/certificate-requests.md), where another administrator approves it if your configuration requires that.

## Request a certificate from an external CA

<p align="center">
<img src="/.gitbook/assets/WD-40-request-a-certificate-from-an-external-ca.gif" alt="How to request a certificate from an external CA tutorial video." width="80%">
</p>

When a CA outside your deployment must sign the certificate, the Dashboard creates a certificate signing request (CSR) for you to send to it.

There is no separate request button. You start from **Issue certificate** and choose **External CA**, and the Dashboard creates the request instead of issuing the certificate straight away.

1. Select **Keys & Certificates** › **Certificates**.
2. Select **Issue certificate**.
3. Choose the **Signing key**, and choose **External CA** as the **Certificate authority**.
4. Under **Subject**, enter the **Common name (CN)** and any other attributes your CA needs.
5. Under **Activation**, choose **Activate immediately** or **Activate manually**.
6. Select **Create CSR**.
7. Select **Copy CSR** or **Download CSR**, and send it to your CA. Then select **Done**.

The request waits under **Pending requests** as **Awaiting certificate**. When your CA sends back the signed certificate:

1. Select **Upload certificate** on the request.
2. Paste the certificate chain in PEM format, with the key's own certificate first, or upload a `.pem`, `.crt` or `.cer` file.
3. Select **Upload**.

If you chose **Activate manually**, the request shows **Issued, not activated**. Select **Activate** when you are ready. To give up on a request, select **Cancel request**. A certificate uploaded for it later is refused.

## Activate or deactivate a certificate

<p align="center">
<img src="/.gitbook/assets/WD-32-activate-or-deactivate-a-certificate.gif" alt="How to activate or deactivate a certificate tutorial video." width="80%">
</p>

Only an active certificate is used. Activate a new certificate to start using it, for example when you renew one that is about to expire. Activating a certificate deactivates the key's current one.

1. Find the certificate in **Keys & Certificates** › **Certificates**, on the **Managed** tab.
2. Open its ⋯ menu and select **Activate** or **Deactivate**.
3. Select **Activate** or **Deactivate** to confirm. When you activate, the dialog names the certificate the new one replaces.

The **Status** column shows **Active**, **Inactive** or **Revoked**.

A managed certificate that has ever been active can't be deleted. Only certificates that were never activated can be. A revoked certificate can't be activated, deactivated or deleted. See [Revoke a certificate](#revoke-a-certificate).

## Revoke a certificate

<p align="center">
<img src="/.gitbook/assets/WD-41-revoke-a-certificate.gif" alt="How to revoke a certificate tutorial video." width="80%">
</p>

Revoke a certificate you no longer trust, or no longer need. A revoked certificate is never attached to signed objects again. Revoking can't be undone.

1. Select **Keys & Certificates** › **Certificates**.
2. Open the certificate's ⋯ menu and select **Revoke**.
3. Choose the **Reason**, for example **Superseded** when it has been replaced.
4. Type the last 8 characters of the certificate's SHA-256 fingerprint, shown in the dialog, to confirm.
5. Select **Revoke**.

The dialog confirms that the certificate is revoked, and says whether its certificate authority was told. For a self-signed certificate there is no CA to tell. For an external CA, revoke the certificate at your CA too.

Before you revoke:

- If you revoke the **active** certificate for a reason other than a compromise, objects the key signs afterwards carry no certificate chain until you activate another one. The dialog asks you to accept this.
- **Key compromise** and **CA compromise** revoke every certificate of that key version and retire the version. The key can't sign until you rotate it. The dialog offers a **Rotate** button.

## Manage trusted certificates

<p align="center">
<img src="/.gitbook/assets/WD-42-manage-trusted-certificates.gif" alt="How to manage trusted certificates tutorial video." width="80%">
</p>

The **Trusted** tab lists the trust anchors your deployment trusts: the certificates of other organisations' CAs. You accept credentials and requests whose certificate chains lead to one of them. Trust anchors you import yourself show the source **Imported**. Ones added by a [trust list](../keys-and-certificates/trust-lists.md) show the list's name.

To import a trust anchor:

1. Select **Keys & Certificates** › **Certificates**, then the **Trusted** tab.
2. Select **Import certificate**.
3. Optionally, enter a **Label**, such as the CA's name.
4. Paste the **Certificate** in PEM format. A trust anchor is a single certificate.
5. Select **Import**.

To stop trusting a CA, open its ⋯ menu, select **Disable**, and confirm. Its chains are no longer trusted, and its public key can't be imported again, even from a VICAL, while it stays disabled. You can **Enable** it again at any time. Use **Edit** to change a certificate's label.

Disable a CA you no longer trust rather than deleting it. A deleted certificate can be imported again.

To work with keys and certificates through the Wallet API, see [Certificates](../../api-guides/certificates/certificates.md).
