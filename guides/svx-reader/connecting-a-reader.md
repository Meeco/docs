# Connecting a Reader

Connecting links one device running SVX Reader to an SVX Wallet. The administrator creates a single-use connection code on the Wallet Dashboard, and the reader scans it. The device generates its own key during connection; no shared secret is installed on it, and each reader can be disconnected on its own.

Before you start, complete [Setting up SVX Wallet](setting-up-svx-wallet.md).

## Who can undertake this operation?

Only SVX Wallet administrators can create a connection code. Anyone holding the reader device can scan it.

## Connect a reader

**On the Wallet Dashboard**

1. Open *Administration › Readers*.
2. Select **Connect a reader**. The *Connect a reader device* dialog shows a QR code and how long it stays valid.

The dialog follows the connection as it happens: *Waiting for a device to scan the code*, then *Code scanned* while the device confirms, then *Reader connected*. Select **Connect another** to create a code for the next device.

If you are not with the device, use **Copy QR code** or **Copy connection link** to send the code to whoever is.

<p align="center">
<img src="/.gitbook/assets/SR_02_Connect_a_reader.gif" alt="Connecting a reader from the Readers page of the Wallet Dashboard." width="700">
</p>

**On the reader**

1. Open SVX Reader. A device that is not connected always starts here; tap **Get started**.
2. Tap **Scan QR code** and allow camera access if asked.
3. Line up the QR code inside the frame.
4. Check the details on the confirmation screen:
   - **Wallet**: the address of the SVX Wallet the reader will work for. Make sure it is yours.
   - **Code expires**: how long the code is still valid.
   - **Device name**: prefilled; change it to something operators and administrators will recognise, such as *Front desk* or *Gate 1*. It is shown on the Readers page and next to every record this reader uploads.
5. Tap **Connect**, then **Start verifying**.

<p align="center">
<img src="/.gitbook/assets/SR_03_Reader_confirm_connection.png" alt="The reader's confirmation screen before connecting." width="260">
</p>

The reader then fetches its requests and trust anchors. On a new connection this can take a few seconds.

> **Note**
> A connection code works once. If it expires or has already been used, the reader shows *This code has expired*. Create a new code on the dashboard and tap **Scan again**.

### If connecting fails

| Message on the reader | What to do |
|---|---|
| *That QR code is not a reader connection code.* | Scan the code from *Administration › Readers*, not another QR code. |
| *This code has expired* | Create a new code and scan it. |
| *This device is already connected to that svx-wallet.* | Disconnect it on the dashboard first if you mean to connect it again. |
| *svx-wallet rejected this device's request.* | Check that the device's date and time are correct, then try again. |
| *Could not reach svx-wallet to connect.* | Check the device's network connection. |

## Check a reader's connection

On the reader, open *Settings › Reader connection*. It shows the connected wallet, the reader's name, when it connected, and its reader ID. **Check for updates** fetches the reader's current details, for example after it was renamed on the dashboard.

<p align="center">
<img src="/.gitbook/assets/SR_04_Reader_connection_details.png" alt="The Reader connection screen on the reader." width="260">
<img src="/.gitbook/assets/SR_05_Reader_settings.png" alt="The reader's Settings tab." width="260">
</p>

## Manage readers

*Administration › Readers* lists every reader connected to the Wallet, with its status, name, device model and operating system, when it was last active and when it connected. Search by name, and sort by name or date.

<p align="center">
<img src="/.gitbook/assets/SR_01_Readers_list.png" alt="The Readers page of the Wallet Dashboard." width="700">
</p>

Each row's actions menu offers:

| Action | Available when | Effect |
|---|---|---|
| **View** | Always | Shows the reader's details, including its key thumbprint. |
| **Rename** | Active | Changes the name shown on the dashboard and on records. The reader picks it up the next time it checks for updates. |
| **Disconnect** | Active | Stops the reader getting new access. Records it has not yet uploaded are lost. A token the reader already holds stays valid for up to 15 minutes, and its reader certificate stays valid until it expires: for a lost or stolen device, also revoke the certificate (see [Reader authentication](managing-templates-and-certificates.md#reader-authentication)). |
| **Delete** | Disconnected | Removes the reader from the list. Its verification requests are kept but no longer show its name. |

A disconnected reader cannot be reconnected. To use the device again, connect it with a new code; it registers as a new reader.

Operators can also disconnect from the device, under *Settings › Reader connection › Disconnect*. Records not yet uploaded are kept on the device in that case, and the reader's certificate is deleted from it.

> **Note**
> Before disconnecting a reader, check on the device that *Settings › Transaction records* shows no records waiting to be sent.

### Connection codes

The **Connection Codes** tab lists every code created, with its status: *Awaiting device*, *Connected*, *Expired* or *Revoked*. A code is shown only when it is created. To stop an unused code from being used, select **Revoke**.

Next: [Operating the Reader](operating-the-reader.md).
