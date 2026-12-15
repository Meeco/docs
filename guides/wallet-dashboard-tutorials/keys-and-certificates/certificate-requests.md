# Certificate Requests

Each time an administrator issues a certificate for one of your keys, the Dashboard records a **request**. So does a revocation or key destruction that needs approval. A request shows what was asked for, who asked, who approved it, and every step since. Your server configuration can make some operations wait for another administrator's approval, for example issuing a certificate for a sensitive key.

Select **Keys & Certificates** › **Requests**.

## Follow a certificate request

<p align="center">
<img src="/.gitbook/assets/WD-52-follow-a-certificate-request.gif" alt="How to follow a certificate request tutorial video." width="80%">
</p>

The page has three tabs:

- **Needs my approval**: requests from other administrators that wait for your decision. The number in brackets shows how many.
- **Open**: requests that wait for approval, for a certificate, or for activation.
- **All**: every request.

Each row shows when the request was made, its **Type** (**Issue**, **Revoke** or **Destroy**), the **Key**, what was requested, its **Approvals**, who it was **Requested by**, and its **Status**. Use the filter beside **Status** to show only some types or statuses.

1. Select the **Open** tab.
2. Select a request to open its details.

The details show the request's status, the key, when and by whom it was requested, and its approvals. **Timeline** lists every step, oldest first.

A request for a certificate from an external CA shows **Waits for certificate** until you upload the certificate the CA sends you. See [Request a certificate from an external CA](../administration/keys-and-certificates.md#request-a-certificate-from-an-external-ca).

## Approve or reject a certificate request

<p align="center">
<img src="/.gitbook/assets/WD-53-approve-or-reject-a-certificate-request.gif" alt="How to approve or reject a certificate request tutorial video." width="80%">
</p>

When an operation needs approval, another administrator must approve it before it happens. You can't approve your own requests.

1. Select the **Needs my approval** tab.
2. Select the request.
3. Optionally, enter what you checked in **Comment (optional)**.
4. Select **Approve** or **Reject**.

**Approvals** shows your decision and your comment. When a request has all the approvals it needs, the operation happens straight away. For a certificate that activates on issue, the status changes to **Activated**, and **Open the certificate** links to it. A rejected request stops, and nothing changes.

## Cancel a certificate request

<p align="center">
<img src="/.gitbook/assets/WD-54-cancel-a-certificate-request.gif" alt="How to cancel a certificate request tutorial video." width="80%">
</p>

Cancel a request you no longer need, for example a request to an external CA that won't be signed. You can cancel a certificate request while it is open. You can cancel a revocation or destruction request only while it waits for approval.

1. Select the **Open** tab.
2. Select the request.
3. Select **Cancel request**.

The request's status changes to **Cancelled**. There is no confirmation step, and you can't reopen a cancelled request.
