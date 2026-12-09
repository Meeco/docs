# Certificate Authorities

Your deployment can run its own **certificate authorities** (CAs). A CA signs certificates for others with a key in your key management service (KMS), and publishes a **certificate revocation list** (CRL) that says which of those certificates are no longer valid. The **IACA** signs the document signer certificates used for ISO mdoc credentials. The **Reader CA** signs the reader authentication certificates of your verifiers, for example the in-store readers that check a customer's credential.

Select **Keys & Certificates** › **Certificate Authorities**.

## View your certificate authorities

<p align="center">
<img src="/.gitbook/assets/WD-49-view-your-certificate-authorities.gif" alt="How to view your certificate authorities tutorial video." width="80%">
</p>

**Our certificate authorities** shows a card for each CA your deployment runs. The card shows the CA's key, whether it is **On** or **Off**, its profile, and the subject and expiry of its CA certificate. The description under the CA's name says what it signs.

1. Find the CA's card.
2. Select a tab:
   - **Generations**: each version of the CA key. The **Active** generation signs new certificates. A **Passive** generation only signs CRLs until its certificates expire.
   - **Issued**: the certificates the CA signed, with their **Subject**, **Serial number**, **Profile**, **Provisioner**, **Expires** date, and **Status**. You can filter by any of these.
   - **CRLs**: the **Current CRL** and the CRLs the CA published before.
   - **Provisioners**: the ways a verifier can get a certificate from the CA, for example with a token from your identity provider or with its current certificate.
   - **Publishing**: the public URLs of the CRL and the CA certificate. Give them to verifiers and wallets. They don't need to sign in to use them.

**Other certificate authorities** lists the other ways your deployment gets certificates: self-signed, an external CA, or an internal CA. The server configuration sets them, so you can't change them here.

A CA can't sign certificates or CRLs until it has a CA certificate. If a CA has none, its card says so and links to **Add a CA certificate**.

## Issue a certificate revocation list

<p align="center">
<img src="/.gitbook/assets/WD-50-issue-a-certificate-revocation-list.gif" alt="How to issue a certificate revocation list tutorial video." width="80%">
</p>

Each CA publishes a new CRL on a schedule, and whenever it revokes a certificate. Issue one yourself when a verifier needs an up-to-date list now.

1. On the CA's card, select the **CRLs** tab.
2. Select **Issue CRL now**.

A message confirms the CRL number, and the new CRL appears at the top of the list with the number of **Revoked certificates** it lists. Select **Download CRL** to save the current CRL.

## Revoke a certificate issued by your CA

<p align="center">
<img src="/.gitbook/assets/WD-51-revoke-a-certificate-issued-by-your-ca.gif" alt="How to revoke a certificate issued by your CA tutorial video." width="80%">
</p>

Revoke a certificate when the device or verifier that holds it should no longer be trusted, for example when a store closes or a reader is lost. You can't undo a revocation.

1. On the CA's card, select the **Issued** tab.
2. Find the certificate. For example, type part of its name in **Subject**.
3. Select **Revoke** on its row.
4. Choose a **Reason**.
5. Select **Revoke**.

The certificate's status changes to **Revoked**, and the CA publishes a new CRL that lists it straight away.

Certificates for your deployment's own keys show **Used by** under the subject. You can't revoke them here. See [Revoke a certificate](../administration/keys-and-certificates.md#revoke-a-certificate) instead.
