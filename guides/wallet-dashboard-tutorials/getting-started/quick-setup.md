# Quick Setup

The fastest way to get a working credential is the **catalog**. It holds ready-made definitions of standard credentials, such as age verification, a mobile driver licence (mDL), or an EU personal ID (PID). Installing one creates, in one step, everything you would otherwise build by hand:

- the **credential schema**, which lists the claims the credential holds,
- the **credential template**, which sets how it is issued, and
- **verification templates**, which say what to ask a wallet to share, such as "Age over 18".

Then you can issue a test credential to a wallet app and verify it, to see the whole flow working.

## Install a credential from the catalog

> 🎬 **Video WD-03 · Install a credential from the catalog.** Coming soon.

Many credentials come in two **formats**. **IETF SD-JWT VC** works with no extra setup. **ISO mdoc** is the format used for mobile driver licences; it embeds your organisation's certificate, so you need one in place before you can install it for issuance. See [Import a certificate](../administration/keys-and-certificates.md#import-a-certificate).

1. Select **Credentials** › **Catalog**.
2. Select a credential, for example **Age Verification**.
3. Choose a **Format** if offered.
4. Under **Install for**, select **Issuance**, **Verification**, or both. Choose **Issuance** if you will give this credential to people, and **Verification** if you will ask people to show it.
5. If you chose **Verification**, pick one or more **Verification templates**, for example **Age over 18**.
6. Select **Install**.

The schema and templates appear under **Credentials**, where you can change them later. See [Issuance](../issuance/README.md) and [Verification](../verification/README.md).

## Issue a test credential

> 🎬 **Video WD-04 · Issue a test credential.** Coming soon.

The **Test** pages let you try the credential with a real wallet app, without writing any code. You need a wallet app that supports OpenID4VCI and OpenID4VP.

The **Test** section appears only when test endpoints are turned on. The test pages need no sign-in, so never turn them on in production.

1. Select **Test** › **Test Issue**.
2. Choose the credential you installed.
3. Choose a sample and select **Fill with sample** to fill in the claims with example values.
4. Select **Create credential offer**.
5. Scan the QR code with the wallet app and accept the credential.

The credential is now in the wallet app, and appears under **Credentials** › **View Credentials**.

## Verify the test credential

> 🎬 **Video WD-05 · Verify the test credential.** Coming soon.

Now ask the wallet app to show the credential back, the way a verifier would.

1. Select **Test** › **Test Verify**.
2. Choose a verification template you installed, for example **Age over 18**.
3. Select **Create verification request**.
4. Scan the QR code with the wallet app, review what it asks for, and share the credential.

The result appears under **Credentials** › **Verification Requests**. See [View a request and its result](../verification/verification-requests.md#view-a-request-and-its-result).
