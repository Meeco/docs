# Certificate Profiles

A **certificate profile** is the set of rules a key's certificates must follow: how long they may be valid, which subject attributes and extensions they need, and which certificate authority may issue them. Each signing key has a profile. Your deployment checks a certificate against its key's profile when it issues one, and when you upload or import a chain.

Profiles come from your deployment's configuration (`system.certificates.profiles` and `system.certificates.key_profiles`), so you can view them here but not change them. The configuration can only make a profile stricter than the built-in one, and a change applies after a restart.

## View a certificate profile

<p align="center">
<img src="/.gitbook/assets/WD-48-view-a-certificate-profile.gif" alt="How to view a certificate profile tutorial video." width="80%">
</p>

1. Select **Keys & Certificates** › **Profiles**. The **Certificate Profiles** page opens.
2. Select a profile to open its details.

The list shows each profile's **Keys**, **Certificate authority**, maximum **Validity**, **Extended key usage**, and **Rules**. A profile your configuration has made stricter is marked **Changed in server configuration**.

The details show every rule, for example the **Key algorithms** allowed, the **Required subject attributes**, the **Key usage**, whether a **CRL distribution point**, **Issuer alternative name** or **Subject alternative name** is required, and the **Chain** rules. Fields your configuration changed are marked **Changed**.

You also see a key's profile in the **Certificate profile** column on **Keys**, and in the **Profile** column of the **Managed** tab on **Certificates**. When you [issue a certificate](../administration/keys-and-certificates.md#issue-a-certificate), the **Validity (days)** hint says when the key's profile limits it.
