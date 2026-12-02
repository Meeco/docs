# Set Up SVX Verify

Select **SVX Verify** › **Settings**. People cannot start a check until a few required details are in. Until then, the page shows **SVX Verify setup is incomplete** and lists what is missing:

- **Brand name**
- **Operating company**
- **Terms of service URL**
- **Privacy policy URL**
- **At least one identity provider**

Save each change with **Save & preview**. The **Preview** beside the form shows what people will see.

## Add your branding and legal links

> 🎬 **Video WD-20 · Add SVX Verify branding and legal links.** Coming soon.

People see your brand on every SVX Verify screen, and your terms and privacy policy before they share anything.

1. Under **Display**, enter your **Brand name** and **Operating company**.
2. Enter your **Terms of service URL**, **Privacy policy URL**, and contact details.
3. Select **Save & preview**.

## Choose identity providers

> 🎬 **Video WD-21 · Choose identity providers.** Coming soon.

An identity provider is an organisation that is authorised to confirm someone's identity details, such as a bank. People pick one from the list you choose here. If their browser can share from a digital wallet on their device, they also see **Share with your digital wallet**.

1. Under **Identity providers**, turn on the providers people can pick from. You need at least one.
2. Select **Save & preview**.

Some providers, such as ConnectID and SelectID, connect through a bridge. They also need the **Bridge integration** settings on this page.

## Choose verification templates

> 🎬 **Video WD-22 · Choose verification templates for SVX Verify.** Coming soon.

The templates you choose set which claims SVX Verify asks for.

1. Under **Verification Templates**, select the templates SVX Verify can use. Select **View** on a template to see the claims it requests.
2. Select **Save & preview**.

SVX Verify can use templates that ask for a single credential. Templates it cannot use, such as ones that ask for several credentials, are hidden with a note. To build a template, see [Verification Templates](../verification/verification-templates.md).

## Set consent and session rules

> 🎬 **Video WD-23 · Set consent and session rules.** Coming soon.

**Consent control** decides how people agree to your terms. **Session policy** decides how long they have to finish.

1. Under **Consent control**, choose whether people must accept the terms themselves before they continue (**Manual terms acceptance**). To show your own consent wording, turn on **Show custom consent text** and enter a message for each language.
2. Under **Session policy**, set the **Session expiry (seconds)**, which is how long a check stays open before the person must start again, and the **Response mode**.
3. Select **Save & preview**.
