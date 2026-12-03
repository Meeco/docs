# Issued Credentials

**Credentials** › **View Credentials** lists the credentials your deployment has issued, so you can check what was issued and when. Search by credential configuration (for example `PhotoID_sd_jwt`) or credential ID. The list doesn't show who holds a credential; open its details to see the claims.

How much you see depends on your deployment. If it is set to store a copy of each issued credential, you see the claims too. If not, you see only the credential's ID, format, and date.

## View an issued credential

<p align="center">
<img src="/.gitbook/assets/WD-12-view-an-issued-credential.gif" alt="How to view an issued credential tutorial video." width="80%">
</p>

1. Find the credential in the list.
2. Open its ⋯ menu and select **View details**.

The details show the credential ID, format, credential configuration, date issued, and, if stored, the claims.

## Delete an issued credential

<p align="center">
<img src="/.gitbook/assets/WD-13-delete-an-issued-credential.gif" alt="How to delete an issued credential tutorial video." width="80%">
</p>

Deleting removes the Dashboard's record of the credential. It does not take the credential back from the holder's wallet. To stop a credential being accepted, it must be revocable and you revoke it through the Wallet API.

1. Open the credential's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

You cannot undo this.
