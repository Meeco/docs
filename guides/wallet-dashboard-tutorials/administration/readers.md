# Readers

A reader is a phone or tablet running the Reader app that verifies credentials in person, for example at a store counter. **Readers** lists the devices connected to your deployment. Here you connect new devices, rename them and disconnect them. Each device connects with its own single-use connection code, and its private key never leaves the device.

Select **Administration** › **Readers**. It has two tabs:

- **Readers**: the connected devices, with their **Status** (**Active** or **Disconnected**), **Device**, **Last Active** and **Registered** date. This tab is selected when the page opens.
- **Connection Codes**: the codes you created, with their status (**Awaiting device**, **Connected**, **Expired** or **Revoked**).

If the page says reader connection is turned off in the server configuration, ask your deployment's operator to set `system.devices.enabled`.

## Connect a reader

<p align="center">
<img src="/.gitbook/assets/WD-55-connect-a-reader.gif" alt="How to connect a reader tutorial video." width="80%">
</p>

Have the device in front of you, with the Reader app installed.

1. Select **Connect a reader**. The Dashboard creates a connection code and shows it as a QR code.
2. On the device, open the Reader app and scan the QR code. The dialog changes to **Confirm on the device**.
3. Confirm the connection on the device. The dialog shows **Reader connected**.
4. Select **Done**.

The reader appears on the **Readers** tab as **Active**. To connect another device straight away, select **Connect another** instead of **Done**.

Each code connects one device, and the dialog counts down the time it stays valid. If it expires, select **Create new code**. To share the code another way, select **Copy QR code** or **Copy connection link**.

## Rename and disconnect a reader

<p align="center">
<img src="/.gitbook/assets/WD-56-rename-and-disconnect-a-reader.gif" alt="How to rename and disconnect a reader tutorial video." width="80%">
</p>

Rename a reader so staff can tell devices apart, for example by store and counter.

1. Open the reader's ⋯ menu and select **Rename**.
2. Enter the new **Device Name** and select **Save changes**.

The device picks up the new name the next time it checks in, so it may show the old one for a little while.

Disconnect a reader that is lost, retired or no longer trusted.

1. Open the reader's ⋯ menu and select **Disconnect**.
2. In **Disconnect this reader?**, select **Disconnect**.

The reader's status changes to **Disconnected**. It can no longer get new access, and any access it already holds ends within 15 minutes. Verification responses on the device that have not synced yet are lost. You cannot undo this. To use the device again, connect it with a new code.

## Revoke a connection code

<p align="center">
<img src="/.gitbook/assets/WD-57-revoke-a-connection-code.gif" alt="How to revoke a connection code tutorial video." width="80%">
</p>

Revoke a code that no device has used yet, for example if someone else may have seen it. Only codes that are **Awaiting device** can be revoked.

1. Select the **Connection Codes** tab.
2. Open the code's ⋯ menu and select **Revoke**.
3. In **Revoke this connection code?**, select **Revoke**.

The code's status changes to **Revoked** and it stops working.
