# Quick Setup

The fastest way to get a working credential is the **catalog**. It holds ready-made definitions of standard credentials, such as a photo ID, a mobile driver licence (mDL), or an EU personal ID (PID). Installing one creates, in one step, everything you would otherwise build by hand:

- the **credential schema**, which lists the claims the credential holds,
- the **credential template**, which sets how it is issued, and
- **verification templates**, which say what to ask a wallet to share, such as "Age over 18".

Then you can issue a test credential to a wallet app and verify it, to see the whole flow working.

## Install a credential from the catalog

<p align="center">
<img src="/.gitbook/assets/WD-03-install-a-credential-from-the-catalog.gif" alt="How to install a credential from the catalog tutorial video." width="80%">
</p>

Many credentials come in two **formats**. **IETF SD-JWT VC** works with no extra setup. **ISO mdoc** is the format used for mobile driver licences; it embeds your organisation's certificate, so you need one in place before you can install it for issuance. Until then, the install button reads **Prerequisite missing**. See [Import a certificate](../administration/keys-and-certificates.md#import-a-certificate).

1. Select **Credentials** › **Catalog**.
2. Select a credential, for example **Photo ID**.
3. Choose a **Format**, for example **IETF SD-JWT VC**.
4. Under **Install for**, select **Issuance**, **Verification**, or both. Choose **Issuance** if you will give this credential to people, and **Verification** if you will ask people to show it.
5. If you chose **Verification**, keep ticked only the **Verification templates** you want, for example **Age over 18**. New presets start ticked.
6. Optional: change the name in **Name (optional)**. It names the schema, the credential template, and the verification templates, and starts as the catalog name. To install the same format a second time, give it a new name. Until you do, the install button reads **Name in use**.
7. Select **Install**.

The **Credential Templates** page opens on the new template. The schema and templates appear under **Credentials**, where you can change them later. See [Issuance](../issuance/README.md) and [Verification](../verification/README.md).

## Issue a test credential

<p align="center">
<img src="/.gitbook/assets/WD-04-issue-a-test-credential.gif" alt="How to issue a test credential tutorial video." width="80%">
</p>

The **Test** pages let you try the credential with a real wallet app, without writing any code. You need a wallet app that supports OpenID4VCI and OpenID4VP.

The **Test** section appears only when test endpoints are turned on. The test pages need no sign-in, so never turn them on in production.

1. Select **Test** › **Test Issue**.
2. Choose the credential you installed. Leave **Issuance method** on **Pre-Authorized Code** unless your wallet app needs the Authorization Code flow. If you turn on **Require transaction code (PIN)**, the page shows a code to type into the wallet app.
3. Choose a **Sample** and select **Fill with sample** to fill in the claims with example values.
4. Select **Create credential offer**.
5. Scan the QR code with the wallet app and accept the credential.

The Test Issue page doesn't change when the wallet accepts. To check, open **Credentials** › **View Credentials**. The newest row is your credential, listed by its credential configuration, for example *PhotoID_sd_jwt*.

## Verify the test credential

<p align="center">
<img src="/.gitbook/assets/WD-05-verify-the-test-credential.gif" alt="How to verify the test credential tutorial video." width="80%">
</p>

Now ask the wallet app to show the credential back, the way a verifier would.

1. Select **Test** › **Test Verify**.
2. Choose a verification template you installed, for example **Photo ID – Age over 18**. Leave **Response mode** on **direct_post** for a wallet app that scans the QR code. **Request name** is optional and defaults to the template name. Leave **Include state parameter** on and **Redirect URI** blank.
3. Select **Create verification request**.
4. Scan the QR code with the wallet app, review what it asks for, and share the credential.

When the wallet shares, the page shows **Response received and verified.** Select **View the verification request** to see the result, or open **Credentials** › **Verification Requests**, where the request's status is **Completed**. See [View a request and its result](../verification/verification-requests.md#view-a-request-and-its-result).
