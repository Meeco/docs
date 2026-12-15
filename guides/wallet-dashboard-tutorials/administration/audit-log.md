# Audit Log

The **Audit Log** records what happens to your deployment's keys, certificates, certificate authorities, certificate requests, credentials and webhooks: what occurred, who or what did it, and when. Use it to check who changed something, follow one request from start to finish, or find failures. The deployment adds events as they occur, and you cannot change or delete them.

Select **Administration** › **Audit Log**. Each row shows the **Time**, the **Event**, the **Item** it affected, who it was **Done by** and the **Result** (**Completed**, **Not permitted** or **Failed**). The newest events are at the top.

## Filter the audit log

<p align="center">
<img src="/.gitbook/assets/WD-58-filter-the-audit-log.gif" alt="How to filter the audit log tutorial video." width="80%">
</p>

1. Select the filter icon in the **Result** column heading.
2. Open a filter and tick the values you want. You can filter by:
   - **Category**, such as **Certificates**, **Keys**, **Requests and approvals** or **Webhooks**
   - **Result**
   - **Done by**: **Administrator**, **System**, **API key** or **Provisioner**
   - **Time**: a **From** and **To** date
3. Select anywhere outside the filter to close it.

The list shows only the matching events. To remove the filters, open the filter again and select **Clear all**.

To find failures, filter **Result** by **Failed**. A stopped webhook delivery shows here as a failed **Webhooks** event. See [Webhook Deliveries](webhook-deliveries.md) to send it again.

## View an audit event

<p align="center">
<img src="/.gitbook/assets/WD-59-view-an-audit-event.gif" alt="How to view an audit event tutorial video." width="80%">
</p>

1. Select an event.
2. In **Event Details**, check what happened. **Related items** links to the keys, certificates and requests the event refers to. **Details** holds extra information, such as the previous status.
3. To see every event from the same request or job, select **Show the events from this request**.

The list then shows only the events with that **Request ID**. To see all events again, select the ✕ beside the **Request ID** above the list.

When an administrator did something, **Done by** shows their account ID rather than their name. To find the name, search for the ID under [Accounts](accounts.md).
