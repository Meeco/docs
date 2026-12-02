# Keys and Certificates

Your deployment signs credentials and requests with keys held in its key management service. Certificates bind those keys to your organisation, and are needed to issue ISO mdoc credentials.

## View keys

> 🎬 **Video WD-30 · View keys.** Coming soon.

1. Select **Administration** › **Keys**.
2. Open a key's ⋯ menu and select **View** to see its details.

## Import a certificate

> 🎬 **Video WD-31 · Import a certificate.** Coming soon.

1. Select **Administration** › **Certificates**.
2. Select **Import certificate**.
3. Choose the **Type**. Choose a signing key if the certificate belongs to one of your keys.
4. Paste the **Certificate** in PEM format. For a signing key, paste the whole chain, leaf certificate first.
5. Select **Import**.

## Activate or deactivate a certificate

> 🎬 **Video WD-32 · Activate or deactivate a certificate.** Coming soon.

1. Find the certificate in **Administration** › **Certificates**.
2. Select **Activate** or **Deactivate**.
3. Confirm.

For how to get a certificate signed, see [Certificates](../../api-guides/certificates/certificates.md).
