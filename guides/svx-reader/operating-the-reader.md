# Operating the Reader

This page covers day-to-day use of SVX Reader once it is [connected to SVX Wallet](connecting-a-reader.md): requesting credentials from a holder, reading the result, and looking after the records the reader keeps.

The app has three tabs: **Requests**, **Records** and **Settings**. The reader's name, set when it was connected, is shown above the title of each tab.

## Request a credential

The **Requests** tab lists the requests this reader can make. Each one comes from a Device Request verification template in SVX Wallet (see [Templates, Certificates and Records](managing-templates-and-certificates.md#verification-templates)) and shows the document type, the template name and how many attributes it asks for.

1. Tap the request you want to make.
2. Choose how to reach the holder's wallet:
   - **Hold to Wallet** (NFC): ask the holder to tap their phone on the back of the reader.
   - **Scan QR Code**: point the reader's camera at the QR code shown on the holder's wallet.
3. Keep the holder's phone near the reader until the check is complete. The screen shows each step: *Request sent*, *Waiting for holder to approve*, *Verify credential*.

Tap **Display attributes** on the scan screen to see exactly which attributes will be requested before you start.

<p align="center">
<img src="/.gitbook/assets/SR_07_Reader_requests.png" alt="The Requests tab listing three requests." width="260">
<img src="/.gitbook/assets/SR_08_Reader_scan_tap.png" alt="The Scan / Tap screen with Hold to Wallet selected." width="260">
</p>

> **Note**
> The holder approves the request on their own phone. If they decline, or the request times out, the reader reports that nothing was presented. How long the reader waits is set under *Settings › Transaction records › Give up on a request after*.

## Read the result

The result screen opens with a verdict, then the checks behind it, then the attributes that were presented.

| Verdict | Meaning |
|---|---|
| **Identity data verified** | Every check passed. The presented attributes can be relied on. |
| **Identity data not verified** | At least one check failed. The failing check and *What to do next* are shown first. Do not rely on the attributes shown. |
| **Rejected** | The operator rejected the result on this screen. It is uploaded as rejected. |

A verified result can carry a warning. The most common one is **Revocation was not confirmed**: the reader could not reach the issuer's revocation list, usually because it is offline, so the credential was checked against everything else. If you did not expect the reader to be offline, tap **Reject this result** to have it recorded as rejected instead.

<p align="center">
<img src="/.gitbook/assets/SR_09_Reader_result_verified.png" alt="A verified result with a 'Revocation was not confirmed' warning." width="260">
<img src="/.gitbook/assets/SR_10_Reader_result_untrusted_issuer.png" alt="A result that failed the 'Issuer trusted' check." width="260">
</p>

If every result fails **Issuer trusted**, the reader has no trust anchor for the issuer. Check *Settings › Trusted issuers* on the reader and the trust anchors uploaded to SVX Wallet (see [Trust anchors](managing-templates-and-certificates.md#trust-anchors)).

From the result screen, **Try again** repeats the same request and **Start new verification** returns to the Requests tab.

## Working offline

The reader keeps working without a network connection. While it is offline:

- an **Offline** pill is shown at the top of each screen; tap it for details, including when SVX Wallet was last reached;
- credentials are still checked against the trust anchors and requests the reader last downloaded, but revocation lists cannot be fetched, so verified results carry the *Revocation was not confirmed* warning;
- completed records are queued and uploaded once a connection is available.

The reader renews its authentication certificate automatically when it is online. If it stays offline past the point the certificate was due for renewal, the scan screen warns that its credentials are overdue and when they will stop working, and eventually that they have run out. Reconnect the reader to the network before then. Before taking a reader offline for a long period, use **Renew certificate** under *Settings › Reader authentication* to start with a fresh certificate.

## Records

Every completed verification is kept on the reader and uploaded to SVX Wallet, where it becomes a verification record (see [Uploaded records](managing-templates-and-certificates.md#uploaded-records)).

The **Records** tab lists them by day, newest first. Filter by **Verified**, **Not verified** or **No answer**. Each row shows whether the record is *Queued* or *Uploaded*, and the banner at the top shows whether everything has been sent; tap **Sync** to upload now rather than waiting for the next automatic upload.

Tap a record to see the verdict, its upload state and the attributes presented. Only attributes the request marked as retained are kept; the rest show as *Not retained*. **Delete record** removes it from this device and from the upload queue.

<p align="center">
<img src="/.gitbook/assets/SR_11_Reader_records.png" alt="The Records tab with filters and upload state." width="260">
<img src="/.gitbook/assets/SR_12_Reader_record_detail.png" alt="A record's detail screen." width="260">
</p>

### Record settings

*Settings › Transaction records* controls what the reader keeps:

| Setting | Effect |
|---|---|
| **Require unlock to view records** | The Records tab asks for the device's PIN, pattern or passcode once, and locks again when the app goes to the background. Needs a screen lock set on the device. |
| **Upload requests that got no answer** | Also uploads requests that expired or that the holder's wallet closed without responding. |
| **Give up on a request after** | Seconds to wait for the holder's wallet. `0` waits indefinitely. |
| **Keep records on this device for** | Days a record stays on the reader. Past that it is deleted from the Records tab **and from the upload queue**, so a record that never reached SVX Wallet is lost. `0` keeps records until the device runs out of room. |

The same screen shows how many records are waiting to be sent.

<p align="center">
<img src="/.gitbook/assets/SR_13_Reader_transaction_records.png" alt="The Transaction records settings screen." width="260">
</p>

> **Note**
> Keep the retention window longer than the longest time the reader may spend offline, or records made while offline can be deleted before they are uploaded.

## Other settings

| Setting | Use |
|---|---|
| **Language** | The language of the reader's screens. Records uploaded to SVX Wallet stay in English. |
| **Reader authentication** | How the reader signs its requests. Leave it on **Use a key certified by svx-wallet** so holders' wallets can see which organisation is asking. Shows until when the current certificate is valid, with **Renew certificate** to get a new one now (see [Reader authentication](managing-templates-and-certificates.md#reader-authentication)). |
| **Trusted issuers** | The IACA certificates and VICALs this reader trusts, as downloaded from SVX Wallet, with **Refresh from svx-wallet** to fetch them now. Certificates can also be imported manually. |
| **Experimental features** | Turns off checks the reader normally insists on, for deployments whose issuers cannot yet pass them. Leave these off unless you have been asked to turn one on. |
| **Error log** | Warnings and errors since the app started, with **Copy** and **Export** for support requests. Cleared when the app restarts. |

<p align="center">
<img src="/.gitbook/assets/SR_06_Reader_trusted_issuer.png" alt="A trusted IACA certificate on the reader." width="260">
<img src="/.gitbook/assets/SR_14_Reader_experimental_features.png" alt="The Experimental features screen." width="260">
</p>
