# Setting up SVX Wallet

Before a reader can connect and verify credentials, SVX Wallet needs four things:

1. The verifier and the internal certificate authority switched on in the server configuration.
2. Reader connection and reader certification switched on in the runtime settings.
3. A Reader CA certificate, so the Wallet can certify readers.
4. At least one trust anchor and one Device Request template, so the reader has something to trust and something to ask for.

Step 1 needs access to the server configuration. Everything else is done in the Wallet Dashboard by an administrator.

## 1. Server configuration

These settings are read at start-up, so the Wallet must be restarted after changing them.

| Setting | Value | Why |
|---|---|---|
| `verifier.enabled` | `true` | Registers the verifier endpoints the reader uses. |
| `system.certificates.authorities.internal_ca.enabled` | `true` | Provisions `ReaderCAKey`, the key that signs reader certificates. |
| `system.certificates.pki_base_url` | The public base URL of the Wallet's `/pki` endpoints | Required by the internal CA; used in the CRL and CA certificate addresses. |
| `system.certificates.profiles.reader_auth.validity` | Optional. `default_days` (default 90) and `max_days` (default and ceiling 1187) | How long each reader certificate lasts. See [Choosing the certificate validity](#choosing-the-certificate-validity). |

If the Wallet sits behind an API gateway, it must route the reader endpoints as follows:

| Endpoint | Access |
|---|---|
| `/devices/*` | Declared on the gateway. Connection and token exchange are unauthenticated; the device signs its own requests. |
| `POST /verifier/reader/certify` | Authenticated |
| `GET /verifier/reader/issuing-ca.pem`, `issuing-ca.der` | Public, so holders' wallets can fetch the Reader CA certificate |
| `GET {pki_base_url}/pki/ReaderCAKey/crl` | Public, so holders' wallets and readers can check for revoked reader certificates |

### Choosing the certificate validity

Each reader keeps one certificate and renews it automatically once it is two thirds of the way through its validity. A reader can therefore work offline for about a third of the validity before it must reach SVX Wallet again: about 30 days at the default of 90.

A longer validity lets readers stay offline longer. A shorter one limits how long a lost reader can go on authenticating: disconnecting a reader stops its renewals but does not revoke the certificate it holds, and a revoked certificate is only refused by wallets that check the revocation list. See [Reader authentication](managing-templates-and-certificates.md#reader-authentication).

## 2. Turn on reader connection and certification

In the Wallet Dashboard, open *Administration › Settings* (see [Settings](../wallet-dashboard-tutorials/administration/settings.md) for how the page works).

1. Under **System › Reader devices**, turn on **Allow readers to connect**. While this is off, the `/devices` endpoints return 404 and no reader can connect.
2. Under **Verifier › Reader certification**, turn on **Enable reader certification**.
3. Save each namespace.

> **Note**
> How long a connection code stays valid is not on the form. It is `system.devices.code_ttl_seconds` (default 86400, one day), which can be changed in the **JSON view** of the System namespace or with `PUT /system/settings/system`. That `PUT` replaces the whole namespace document, so read it first and send it back with only that key changed.

## 3. Issue the Reader CA certificate

The Reader CA signs the certificates readers use to authenticate themselves to holders' wallets. `ReaderCAKey` is created automatically when the internal CA is enabled; it needs a CA certificate before it can sign anything.

1. Open *Keys & Certificates › Certificate Authorities*. The `ReaderCAKey` card warns that it has no CA certificate.
2. Select **Add a CA certificate**, or open *Certificates › Managed* and select **Issue certificate**.
3. Choose `ReaderCAKey` as the **Signing key** and the internal CA as the **Certificate authority**, and fill in the **Subject**. The country, organisation and organisational unit are copied into every reader certificate, so use your organisation's details.
4. Choose **Activate immediately**.

The certificate is issued straight away as a self-signed root.

**Share the Reader CA certificate with holder wallets.** A holder's wallet decides whether to trust a reader by checking its certificate against the Reader CA. Wallet providers can fetch it from `GET /verifier/reader/issuing-ca.pem` and should check the `X-Certificate-Fingerprint-SHA256` header against a fingerprint you give them separately. Until a holder's wallet trusts it, requests from your readers are signed but treated as coming from an unknown reader.

For more on the Certificates page, see [Keys and Certificates](../wallet-dashboard-tutorials/administration/keys-and-certificates.md). For the server-side detail, see [Certificates](../api-guides/certificates/certificates.md) and [Certificates and Trust Chains](../../concepts/certificates-and-trust-chains.md).

## 4. Add trust anchors and templates

The reader can connect without these, but it cannot do anything useful:

- With **no trust anchors**, every credential fails the *Issuer trusted* check.
- With **no Device Request templates**, the Requests tab on the reader is empty.

Both are described in [Templates, Certificates and Records](managing-templates-and-certificates.md).

## Checklist

| Check | Where |
|---|---|
| *Administration › Readers* shows the Readers page rather than a "turned off" notice | Wallet Dashboard |
| `ReaderCAKey` has an active CA certificate | *Certificate Authorities* |
| At least one enabled certificate on *Certificates › Trusted* | *Certificates* |
| At least one template of type *ISO 18013-5 Device Request* | *Verification Templates* |

Next: [Connecting a Reader](connecting-a-reader.md).
