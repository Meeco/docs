# Verification Requests

Each time you ask someone to share a credential, SVX creates a verification request. **Credentials** › **Verification Requests** lists every request with its status, so you can see what was asked, what came back, and whether it passed.

A request has one of three statuses:

- **Pending**: the wallet has not responded yet.
- **Completed**: the wallet responded and the response passed verification.
- **Failed**: the wallet responded, but the response failed verification.

Each row's ⋯ menu holds the actions for that request.

## View a request and its result

<p align="center">
<img src="/.gitbook/assets/WD-18-view-a-verification-request-and-its-result.gif" alt="How to view a verification request and its result tutorial video." width="80%">
</p>

The status tells you whether the response passed when it arrived. Open the request to see each check and the claims that were shared.

1. Open the request's ⋯ menu and select **View**. The response details open in a side panel.
2. Select **View details** to open the request's page.
3. Check the **Request History** for each step, newest first, from **Request created** to **Response received**. If you are waiting for a response, select the refresh icon next to **Request History**.
4. Select a response in the history. Its details show:
   - whether it was **Verified** or **Verification Failed**, with a result for each credential (select a credential with problems to see them),
   - the **Received Claims** the wallet shared, with each credential's type and issuer, and
   - the full **JSON Response**, for developers. It shows every check, including failures that are not about one credential.

## Delete a request

<p align="center">
<img src="/.gitbook/assets/WD-19-delete-a-verification-request.gif" alt="How to delete a verification request tutorial video." width="80%">
</p>

1. Open the request's ⋯ menu and select **Delete**.
2. Select **Delete** to confirm.

This removes the request and its responses. You cannot undo this.
