# SVX 4.3.1 Release Notes

**Software Release Date:** 2 December 2026

**Summary:**

This is a maintenance release for the SVX Platform.

## Bug Fixes

- `POST /token` no longer returns a `500` for an authorization code from a wallet-initiated issuance flow (one that did not start from a credential offer).
