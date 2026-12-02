# Verification

Build your own verification templates when the [catalog](quick-setup.md) presets do not ask for what you need. A **verification template** says which credentials and claims you ask a wallet to share.

## Create a verification template

> 🎬 **Video WD-09 · Create a verification template.** Coming soon.

1. Select **Credentials** › **Verification Templates**.
2. Select **Create template**.
3. Enter a **Template Name** (letters, numbers, hyphens, and underscores) and a **Purpose** that the holder will see.
4. Choose the credential and the claims to request in the **Basic Editor**. Use **JSON Editor (Advanced)** for anything the basic editor cannot express.
5. Select **Create**.

To change or copy a template later, open its ⋯ menu and select **Edit** or **Duplicate**.

Your systems create verification requests from the template through the Wallet API. See [Verification Requests](../api-guides/credentials/verification-requests.md). To try it first, use [Test Verify](quick-setup.md#verify-the-test-credential).

## View verification requests and results

> 🎬 **Video WD-10 · View verification requests and results.** Coming soon.

1. Select **Credentials** › **Verification Requests**.
2. Open a request's ⋯ menu and select **View**.

Each request shows its status (**Pending**, **Completed**, or **Failed**) and its history. Open the response to see whether it was **Verified**, which claims the wallet shared, and the full **JSON Response**.

For the detail behind each field, see [Verification Templates](../api-guides/credentials/verification-templates.md).
