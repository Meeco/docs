# Quick Setup

The catalog holds ready-made standard credentials, such as age verification, an mDL, or an EU PID. Installing one creates everything you need to issue and verify it in one step.

## Install a credential from the catalog

> 🎬 **Video WD-03 · Install a credential from the catalog.** Coming soon.

1. Select **Credentials** › **Catalog**.
2. Select a credential, for example **Age Verification**.
3. Choose a **Format** if offered. **IETF SD-JWT VC** works with no extra setup. **ISO mdoc** needs a certificate first. See [Import a certificate](../administration/keys-and-certificates.md#import-a-certificate).
4. Under **Install for**, select **Issuance**, **Verification**, or both.
5. If you chose **Verification**, pick one or more **Verification templates**, for example **Age over 18**.
6. Select **Install**.

The Dashboard creates the credential schema, the credential template, and the verification templates you picked.

## Issue a test credential

> 🎬 **Video WD-04 · Issue a test credential.** Coming soon.

You need a wallet app that supports OpenID4VCI and OpenID4VP. The **Test** section appears only when test endpoints are turned on. Do not turn them on in production.

1. Select **Test** › **Test Issue**.
2. Choose the credential you installed.
3. Choose a sample and select **Fill with sample**.
4. Select **Create credential offer**.
5. Scan the QR code with the wallet app and accept the credential.

## Verify the test credential

> 🎬 **Video WD-05 · Verify the test credential.** Coming soon.

1. Select **Test** › **Test Verify**.
2. Choose a verification template you installed, for example **Age over 18**.
3. Select **Create verification request**.
4. Scan the QR code with the wallet app and share the credential.

See the result under **Credentials** › **Verification Requests**. See [Verification Requests](../verification/verification-requests.md#view-a-request-and-its-result).
