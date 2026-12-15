# Issued Credentials

**Credentials** › **View Credentials** lists the credentials your deployment has issued, so you can check what was issued and when. Search by credential configuration (for example `PhotoID_sd_jwt`) or credential ID, or filter by format, credential configuration, or date issued. The list doesn't show who holds a credential; open its details to see the claims.

Each row shows the credential's **Status**: **Valid**, **Not yet valid**, **Expired**, **Revoked**, or **Unknown** for a credential issued before the Dashboard recorded validity periods.

How much you see depends on your deployment. If it is set to store a copy of each issued credential, you see the claims too. If not, you see only the credential's ID, format, date, and status.

## View an issued credential

<p align="center">
<img src="/.gitbook/assets/WD-12-view-an-issued-credential.gif" alt="How to view an issued credential tutorial video." width="80%">
</p>

1. Find the credential in the list.
2. Open its ⋯ menu and select **View details**.

The details show the credential ID, format, credential configuration, date issued, its **Status**, **Valid From** and **Valid Until**, its **Revocation** entry, and, if stored, the claims. **Valid From** and **Valid Until** may be rounded to the hour.

## Revoke an issued credential

<p align="center">
<img src="/.gitbook/assets/WD-36-revoke-an-issued-credential.gif" alt="How to revoke an issued credential tutorial video." width="80%">
</p>

Revoke a credential when it must no longer be accepted, for example when a customer closes their account. The credential stays in the holder's wallet, but its status list entry marks it as revoked, and verifiers that check the status list refuse it.

You can revoke only a credential that has a status list entry, which means it was issued from a template with **Revocable** turned on. Its details show under **Revocation** whether it has one.

1. Open the credential's ⋯ menu and select **Revoke**. You can also select **Revoke** in the credential's details.
2. Select **Revoke** to confirm.

The **Status** changes to **Revoked**, and the details show the credential's position on the status list under **Revocation**. You cannot undo this.

## Delete an issued credential

<p align="center">
<img src="/.gitbook/assets/WD-13-delete-an-issued-credential.gif" alt="How to delete an issued credential tutorial video." width="80%">
</p>

Deleting removes the Dashboard's record of the credential. It does not take the credential back from the holder's wallet. To stop a credential being accepted, revoke it first. See [Revoke an issued credential](#revoke-an-issued-credential).

1. Open the credential's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.
