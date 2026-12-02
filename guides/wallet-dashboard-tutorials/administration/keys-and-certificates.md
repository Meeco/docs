# Keys and Certificates

Your deployment signs everything it issues with **keys** held in its key management service (KMS). Signing is what lets others check that a credential came from you and has not been changed.

A **certificate** links one of those keys to your organisation's identity, so others can trust the signature without knowing the key in advance. Some features need a certificate before they work:

- issuing **ISO mdoc** credentials needs one on the credential key, and
- letting verifiers check whether a credential was revoked needs one on the status list key.

## View keys

> 🎬 **Video WD-30 · View keys.** Coming soon.

**Keys** lists the keys your deployment holds. Each one shows its name, type, purpose, and what it is used for.

1. Select **Administration** › **Keys**.
2. Open a key's ⋯ menu and select **View** to see its details.

From the ⋯ menu you can also copy a key's public key as a JWKS, for example when a partner needs it.

## Import a certificate

> 🎬 **Video WD-31 · Import a certificate.** Coming soon.

There are three types of certificate:

- **Managed**: belongs to one of your keys. While it is active, it is attached to what that key signs.
- **Trust anchor**: belongs to someone else. You accept credentials and requests signed under it.
- **IACA**: an issuing authority's certificate, used to check ISO mdoc credentials.

1. Select **Administration** › **Certificates**.
2. Select **Import certificate**.
3. Choose the **Type**. For a managed certificate, also choose the **Signing key** it belongs to.
4. Paste the **Certificate** in PEM format. For a managed certificate, paste the whole chain, with the key's own certificate first.
5. Select **Import**.

If the key already has an active certificate, the new one is imported inactive, so you can switch over when you are ready.

## Activate or deactivate a certificate

> 🎬 **Video WD-32 · Activate or deactivate a certificate.** Coming soon.

Only an active certificate is used. Activate a new certificate to start using it, for example when you renew one that is about to expire.

1. Find the certificate in **Administration** › **Certificates**.
2. Select **Activate** or **Deactivate**.
3. Confirm.

For how to get a certificate signed, see [Certificates](../../api-guides/certificates/certificates.md).
