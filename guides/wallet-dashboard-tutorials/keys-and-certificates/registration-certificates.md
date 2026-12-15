# Registration Certificates

A **registration certificate** (ETSI TS 119 475) is issued by a registrar and records what your organisation is registered to do. An issuer's registration certificate says which credentials it may issue. A verifier's says which credentials and claims it may request, and why. Wallets can check them, so a person can see that a request is one you are allowed to make.

Issuer and verifier certificates are listed together. The **Purpose** column tells them apart: **Issuance** or **Verification**.

Select **Keys & Certificates** › **Registration certificates**. Each row's ⋯ menu holds the actions for that certificate.

## Import a registration certificate

<p align="center">
<img src="/.gitbook/assets/WD-46-import-a-registration-certificate.gif" alt="How to import a registration certificate tutorial video." width="80%">
</p>

Your registrar gives you the certificate as a JWT. The same certificate can be imported only once.

1. Select **Import certificate**.
2. Paste the **Registration certificate (JWT)**.
3. Leave the **Type** as **Detect from the certificate**. The form shows what it detected, for example **Detected from the certificate: Verification.** Choose a type yourself only when the certificate describes both issuing and requesting, or neither.
4. Select **Import**.

The certificate's details open. The first certificate of each purpose is active as soon as you import it:

- An active **issuance** certificate is published in your signed issuer metadata. Only one can be active at a time.
- An active **verification** certificate can be sent to wallets by the verification templates that link it. Several can be active at once.

## View a registration certificate

<p align="center">
<img src="/.gitbook/assets/WD-47-view-a-registration-certificate.gif" alt="How to view a registration certificate tutorial video." width="80%">
</p>

1. Select the certificate, or open its ⋯ menu and select **View**.

The details show:

- the **Name** and **Registered identifier** of the registered organisation, and the certificate's **Validity**,
- for a verifier, the **Purpose** it gave, what it is **Registered to request** (credential types, formats, and claims), and its **Linked verification templates**,
- for an issuer, what it is **Registered to issue**, and
- the certificate **Chain** of the registrar that signed it.

To stop using a certificate, open its ⋯ menu, select **Deactivate**, and confirm. You can activate it again later. You can delete a certificate only if it was never active and no verification template links it.
