# Set Up SVX Verify

Select **SVX Verify** › **Settings**. People cannot start a check until a few required details are in. Until then, the page shows **SVX Verify setup is incomplete** and lists what is missing:

- **Brand name**
- **Operating company**
- **Terms of service URL**
- **Privacy policy URL**
- **At least one identity provider**

The form also needs your **Country code**, **Address line 1** and **Address line 2** before you can save.

Select **Save** to save your changes. Once you have chosen a verification template, **Save & preview** saves and opens the SVX Verify page in a new tab so you can try it. The **Preview** beside the form updates as you type.

These settings are stored in the **Verifier** settings namespace with your other verifier settings. Resetting that namespace in **Administration** › **Settings** clears all of your SVX Verify setup, and also resets the rest of the verifier configuration, such as the Reader CA. See [Settings](../administration/settings.md).

## Add your branding and legal links

<p align="center">
<img src="/.gitbook/assets/WD-20-add-svx-verify-branding-and-legal-links.gif" alt="How to add SVX Verify branding and legal links tutorial video." width="80%">
</p>

People see your brand on every SVX Verify screen, and your terms and privacy policy before they share anything.

1. Under **Display**, choose the **SVX Verify Title**, enter your **Brand name**, upload a **Brand logo**, and choose the **Operating company name** (**Meeco** or **DNP**), which sets the logo in the page footer.
2. Enter the **Terms URL** and **Privacy URL**.
3. Under **Contact information**, enter the **Country code** and both **Address lines**, and optionally a contact email, contact form URL and phone number.
4. Turn on at least one identity provider (see [Choose identity providers](#choose-identity-providers)). You can't save until one is on.
5. Select **Save**.

## Choose identity providers

<p align="center">
<img src="/.gitbook/assets/WD-21-choose-identity-providers.gif" alt="How to choose identity providers tutorial video." width="80%">
</p>

An identity provider is an organisation that is authorised to confirm someone's identity details, such as a bank. People pick one from the list you choose here. If their browser can share from a digital wallet on their device, and your verifier has a client identifier (see Session policy), they also see **Share with your digital wallet**.

1. Under **Identity providers**, turn on the providers people can pick from. You need at least one. Each one appears in the **Preview** straight away.
2. Select **Save**.

ConnectID and Select ID connect through a bridge. They stay switched off until you fill in **Bridge authorize URL** and **Bridge client ID** under **Bridge integration**.

## Choose verification templates

<p align="center">
<img src="/.gitbook/assets/WD-22-choose-verification-templates-for-svx-verify.gif" alt="How to choose verification templates for SVX Verify tutorial video." width="80%">
</p>

The templates you choose set which claims SVX Verify asks for.

1. Under **Verification Templates**, open **Templates** and select the templates SVX Verify can use.
2. Select a template's card to see the claims it requests. The **Preview** shows them as the person will see them.
3. Select **Save**. To also try the SVX Verify page in a new tab, select **Save & preview** instead.

SVX Verify can use templates that ask for a single credential. Templates it cannot use, such as ones that ask for several credentials, are hidden with a note. To build a template, see [Verification Templates](../verification/verification-templates.md).

## Set consent and session rules

<p align="center">
<img src="/.gitbook/assets/WD-23-set-consent-and-session-rules.gif" alt="How to set consent and session rules tutorial video." width="80%">
</p>

**Consent control** decides how people agree to your terms. **Session policy** decides how long they have to finish.

1. Under **Consent control**, choose whether people must accept the terms themselves before they continue (**Manual terms acceptance**). To show your own consent wording, turn on **Show custom consent text** and enter the message in English. You can add Japanese, Korean and Cantonese; a language left empty shows the English text.
2. Under **Session policy**, set the **Session expiry (seconds)**, which is how long a check stays open before the person must start again (default 600, from 60 to 604800). Set the **Response mode** (default **direct_post.jwt**), and whether the request can be opened more than once (**Allow multiple presentation request loads**).
3. Select **Save**. To also try the SVX Verify page in a new tab, select **Save & preview** instead.
