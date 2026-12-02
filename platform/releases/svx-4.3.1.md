# SVX 4.3.1 Release Notes

**Software Release Date:** 2 December 2026

**Summary:**

This is a maintenance release for SVX.

## Bug Fixes

- Fixed the SVX Wallet token endpoint returning an error when a wallet exchanged an authorization code from a wallet-initiated issuance flow, one that did not start from a credential offer. The access token was issued, but the request then failed while updating the credential offer that does not exist in this flow, so the wallet received an error instead of its token. The offer is now only updated when the flow started from one, and wallet-initiated issuance completes normally.
