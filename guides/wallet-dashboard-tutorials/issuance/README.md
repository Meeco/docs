# Issuance

Issuing a credential means giving a person a digitally signed record, such as a licence or a membership, that they keep in their wallet app. Anyone they show it to can check that your organisation issued it and that nobody has changed it.

Every credential you issue is built from two things:

- A **credential schema** lists the claims the credential holds, such as name, date of birth, or licence number.
- A **credential template** sets how it is issued: which schema, which format, how long it is valid, whether you can revoke it, and how it looks in the wallet.

The [catalog](../getting-started/quick-setup.md) creates both for standard credentials. Build your own here when you need a credential the catalog does not have.

| Tutorial | What you learn |
| --- | --- |
| [Credential Schemas](credential-schemas.md) | Create, edit, and delete the schemas that define a credential's claims. |
| [Credential Templates](credential-templates.md) | Create, edit, and delete the templates you issue credentials from. |
| [Issued Credentials](issued-credentials.md) | Find, view, revoke, and delete the credentials you have issued. |

The Dashboard sets credentials up. Your own systems issue them to people through the Wallet API. See [Issue Credentials](../../api-guides/credentials/issue-credentials.md).
