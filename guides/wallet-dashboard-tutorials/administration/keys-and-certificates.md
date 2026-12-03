# Keys and Certificates

Your deployment signs everything it issues with **keys** held in its key management service (KMS). Signing is what lets others check that a credential came from you and has not been changed.

A **certificate** links one of those keys to your organisation's identity, so others can trust the signature without knowing the key in advance. Some features need a certificate before they work:

- issuing **ISO mdoc** credentials needs one on the credential key, and
- letting verifiers check whether a credential was revoked needs one on the status list key.

## View keys

<p align="center">
<img src="/.gitbook/assets/WD-30-view-keys.gif" alt="How to view keys tutorial video." width="80%">
</p>

**Keys** lists the keys your deployment holds. Each one shows its name, type, purpose, adapter, and how often it has been used. Open it to see what it is used for. Keys are set in the deployment's configuration, so you can't change them here.

1. Select **Administration** › **Keys**.
2. Open a key's ⋯ menu and select **View** to see its details.

From the ⋯ menu you can also copy a key's public key as a JWKS, for example when a partner needs it. You can also start a certificate import for a key from its details (**Import certificate**).

## Import a certificate

<p align="center">
<img src="/.gitbook/assets/WD-31-import-a-certificate.gif" alt="How to import a certificate tutorial video." width="80%">
</p>

The Dashboard imports two types of certificate:

- **Trust anchor**: belongs to someone else. You accept credentials and requests issued under it. This is the default.
- **Managed**: belongs to one of your keys. While it is active, it is included in what that key signs.

IACA certificates, used to check ISO mdoc credentials, are added through the API.

1. Select **Administration** › **Certificates**.
2. Select **Import certificate**.
3. Choose the **Type**. For a managed certificate, also choose the **Signing key** it belongs to.
4. Paste the **Certificate** in PEM format. For a managed certificate, paste the whole chain, with the key's own certificate first. The form shows how many certificates it found.
5. Select **Import**.

The certificate's details open. A key's first certificate is active straight away. If the key already has an active certificate, the new one is imported inactive, so you can switch over when you are ready.

## Activate or deactivate a certificate

<p align="center">
<img src="/.gitbook/assets/WD-32-activate-or-deactivate-a-certificate.gif" alt="How to activate or deactivate a certificate tutorial video." width="80%">
</p>

Only an active certificate is used. Activate a new certificate to start using it, for example when you renew one that is about to expire. Activating a certificate deactivates the key's current one.

1. Find the certificate in **Administration** › **Certificates**.
2. Open its ⋯ menu and select **Activate** or **Deactivate**.
3. Confirm.

A managed certificate that has ever been active can't be deleted. Only certificates that were never activated can be.

For how to get a certificate signed, see [Certificates](../../api-guides/certificates/certificates.md).
