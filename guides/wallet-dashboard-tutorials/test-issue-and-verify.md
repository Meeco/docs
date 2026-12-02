# Test Issue and Verify

Use the **Test** section to try a credential end to end with a wallet app that supports OpenID4VCI and OpenID4VP. The section appears only when test endpoints are turned on. Do not turn them on in production.

## Issue a test credential

> 🎬 **Video WD-07 · Issue a test credential.** Coming soon.

1. Select **Test** › **Test Issue**.
2. Choose the credential.
3. Fill in the claims. For catalog credentials, choose a sample and select **Fill with sample**.
4. Select **Create credential offer**.
5. Scan the QR code with the wallet app and accept the credential.

## Verify a test credential

> 🎬 **Video WD-08 · Verify a test credential.** Coming soon.

1. Select **Test** › **Test Verify**.
2. Choose a verification template.
3. Select **Create verification request**.
4. Scan the QR code with the wallet app and share the credential.

The result appears under **Credentials** › **Verification Requests**. To do this from your own systems, see [Issue Credentials](../api-guides/credentials/issue-credentials.md) and [Verification Requests](../api-guides/credentials/verification-requests.md).
