# SVX Reader

SVX Reader is a mobile app that verifies credentials in person. It requests an ISO/IEC 18013-5 mobile document (mdoc), such as a mobile driving licence, from a holder's wallet over NFC or a QR code, checks it, and shows the operator the result.

A reader works on behalf of one SVX Wallet. The Wallet supplies everything the reader needs and receives everything it produces:

| From SVX Wallet to the reader | From the reader to SVX Wallet |
|---|---|
| **Requests**: the Device Request verification templates the reader can make | **Verification records**: every completed verification, uploaded as a verification request |
| **Trust anchors**: the IACA certificates of the issuers the reader trusts | |
| **Reader certificates**: the certificate each reader signs its requests with, so holders' wallets can see which organisation is asking | |

## How the pieces fit

1. An administrator prepares SVX Wallet: turns on reader connection and reader certification, issues the Reader CA certificate, uploads trust anchors and creates Device Request templates. See [Setting up SVX Wallet](setting-up-svx-wallet.md).
2. The administrator creates a connection code on the Wallet Dashboard and the reader scans it. The reader is then listed under *Administration › Readers*. See [Connecting a Reader](connecting-a-reader.md).
3. The reader downloads its requests and trust anchors, and operators start verifying. See [Operating the Reader](operating-the-reader.md).
4. Administrators keep templates and certificates current and review the records readers upload. See [Templates, Certificates and Records](managing-templates-and-certificates.md).

## Who does what

| Task | Who | Where |
|---|---|---|
| Server configuration (verifier, internal CA) | Whoever deploys SVX Wallet | Server configuration file, then a restart |
| Runtime settings, certificates, templates, readers | SVX Wallet administrator | Wallet Dashboard |
| Verifying credentials, managing records on the device | Reader operator | SVX Reader app |

## In this section

* [Setting up SVX Wallet](setting-up-svx-wallet.md)
* [Connecting a Reader](connecting-a-reader.md)
* [Operating the Reader](operating-the-reader.md)
* [Templates, Certificates and Records](managing-templates-and-certificates.md)
