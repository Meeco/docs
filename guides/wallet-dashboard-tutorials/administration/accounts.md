# Accounts

**Accounts** lists the people who can sign in to the Dashboard with a passkey. It appears only when your deployment uses passkey sign-in. If your deployment uses your organisation's identity provider instead, access is managed there.

Select **Administration** › **Accounts**. It has two tabs:

- **Active**: administrators who have set up a passkey and can sign in. This tab is selected when the page opens.
- **Pending**: invitations that have not been used yet.

Each row shows the administrator's name and account ID. The [Audit Log](audit-log.md) and **Settings** identify administrators by this ID.

## Invite an administrator

<p align="center">
<img src="/.gitbook/assets/WD-24-invite-an-administrator.gif" alt="How to invite an administrator tutorial video." width="80%">
</p>

An invitation is a one-time link. The new administrator opens it on their device to set up a passkey.

1. Select **New invitation**.
2. Enter a **Display name**, the name the administrator appears under.
3. Select **New invitation**.
4. Select the copy icon beside **Invitation link**, send the link to the new administrator, then select **Done**.

The invitation appears on the **Pending** tab. The link is shown only once, and it expires after 24 hours. The panel shows the exact time. Send it straight away, through a channel only that person can read. If it is lost or expires, revoke it and create a new one. See [Set up your passkey](../getting-started/sign-in-and-navigation.md#set-up-your-passkey) for what they do next.

## Revoke an invitation

<p align="center">
<img src="/.gitbook/assets/WD-25-revoke-an-invitation.gif" alt="How to revoke an invitation tutorial video." width="80%">
</p>

Revoke an invitation that was sent to the wrong person or may have been seen by someone else. The link stops working.

1. Select the **Pending** tab.
2. Open the invitation's ⋯ menu and select **Delete**.
3. In **Revoke invitation?**, select **Delete**.

## Remove an administrator

<p align="center">
<img src="/.gitbook/assets/WD-26-remove-an-administrator.gif" alt="How to remove an administrator tutorial video." width="80%">
</p>

Remove administrators who no longer need access, for example when they leave.

1. On the **Active** tab, open the administrator's ⋯ menu and select **Delete**.
2. In **Remove administrator?**, select **Delete**.

You cannot undo this. To give them access again, send a new invitation.

To rename an administrator instead, open their ⋯ menu and select **Edit display name**.
