# Automatic WhatsApp Messages

!!! info "Important"

    **Automatic WhatsApp Messages** are introduced in **RealHomes CRM v1.1.0** and need **Easy Real Estate v3.2.0** or later.

Your site can send a WhatsApp message the moment something happens: thank a buyer for an inquiry, or tell an agent about a new lead. Messages are sent by [CRM Automations](crm-automations.md) through Meta's WhatsApp Business Platform.

!!! tip
    You don't need any of this for the **Reply on WhatsApp** links, where an agent opens the chat and presses send. See [Reply to Leads on WhatsApp](realhomes-crm.md#step-7-reply-to-leads-on-whatsapp).

---

## What You Need

- A Meta business account with the **WhatsApp Business Platform** set up and a phone number added to it. The free WhatsApp Business app on a phone is not enough.
- At least one **approved message template**, created in Meta's WhatsApp Manager. Meta only lets businesses start a conversation with an approved template.
- A payment method in your Meta account. Meta charges you directly for the messages it delivers. RealHomes adds no fee.

For help with your Meta account, phone number or template approval, contact Meta support.

---

## Connect WhatsApp

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">WhatsApp</span>

| Setting | What to enter |
| --- | --- |
| **Phone Number ID** | The ID of your WhatsApp number from your Meta app. This is not the phone number itself. |
| **WhatsApp Business Account ID** | The ID of your WhatsApp Business Account, shown on the same screen. |
| **Access Token** | A permanent system user token that can manage and send WhatsApp messages. Temporary tokens stop working after about a day. |
| **Default Country Code** | Added to phone numbers typed without one. |

Save the settings, then click **Check connection**. You'll see your business name and how many approved templates you can use. Choose a template, enter your own number and click **Send test message** to try it.

!!! note
    Keep the access token private. It can also be set in `wp-config.php`, which keeps it out of the database:

    ```php
    define( 'REALHOMES_CRM_WHATSAPP_TOKEN', 'your-token' );
    ```

---

## Ask for Consent

People must agree before you message them on WhatsApp. Once WhatsApp is connected, an optional checkbox appears on your contact, agent, inquiry and schedule a tour forms. It is never ticked in advance.

| Setting | What it does |
| --- | --- |
| **Consent Checkbox on Forms** | Shows or hides the checkbox. |
| **Consent Text** | The text beside it, for example "Send me updates about my inquiry on WhatsApp." |

!!! note
    On forms built with the **RH: Inquiry Form** Elementor widget, the checkbox appears with the **GDPR Agreement & Recaptcha** field. Add that field to the form if it isn't there.

The date a lead agreed is shown as **WhatsApp Consent** in the lead's details. Leads without consent never get an automatic message. If someone agrees by phone or in person, edit the lead and tick **The lead agreed to WhatsApp messages**. Untick it when they ask you to stop.

---

## Send Messages with a Rule

1. Open <span class="nav-step">CRM</span> ➤ <span class="nav-step">Automations</span> and add or edit a rule.
2. Under **Then**, add the action **Send a WhatsApp message**.
3. Choose who gets it: **The lead** or **The agent**. For agents, the **WhatsApp Number** on the agent's profile is used, then the mobile number.
4. Choose a template. The message is shown, with a field for each blank such as `{{1}}`.
5. Fill each field with text or a [placeholder](crm-automations.md#placeholders), for example `{lead_name}` or `{property_title}`.
6. Save the rule.

If you've just had a template approved, click **Refresh templates** to see it.

**Example template** for a thank-you message:

```text
Hi {{1}}, thank you for your inquiry about {{2}}. {{3}} will contact you shortly.
```

Use it with the trigger **A new inquiry arrives**, and fill the fields with `{lead_name}`, `{property_title}` and `{agent_name}`.

### **Which templates work**

Templates with text, a text or image header, a footer, quick replies, phone buttons and link buttons. An image header uses the property's featured image, which must be a JPG or PNG. Templates with video, documents, carousels, login codes or other special buttons are not listed.

For a link button that opens the property, set its URL in Meta to your site address followed by `{{1}}`, such as `https://example.com/{{1}}`, and fill the field with `{property_link}`.

---

## See If Messages Were Delivered

Without this step, **Run history** shows only that WhatsApp accepted a message. Turn on **Delivery Updates** and it also shows if the message was delivered, read or failed, with the reason.

!!! note
    Meta can only send updates to a public site with a valid HTTPS certificate, so this doesn't work on a local site.

1. In your Meta app, open **App settings** ➤ **Basic** and copy the **App Secret**.
2. Go to <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">WhatsApp</span>, paste it in **App Secret** and save.
3. Copy the **Callback URL** and **Verify Token** shown under it.
4. In your Meta app, open the **Configuration** page of the WhatsApp settings, paste both values and save.
5. On the same page, subscribe to the **messages** field.
6. Back in RealHomes, click **Check connection**, then send a test message. The result appears on the screen within a few seconds.

| In Run history | Meaning |
| --- | --- |
| **Sent, not delivered yet** | WhatsApp has the message, but the phone hasn't received it. It may be off or offline. |
| **Delivered** | The message reached the phone. |
| **Read** | The person opened it. Shown only if their read receipts are on. |
| **Failed** | Meta didn't deliver it. The reason is shown beside it. |

If no updates arrive, check that your Meta app is published and that no security plugin blocks the WordPress REST API for visitors.

Like the access token, the App Secret can be set in `wp-config.php`:

```php
define( 'REALHOMES_CRM_WHATSAPP_APP_SECRET', 'your-app-secret' );
```

---

## Good to Know

- The same template goes to the same lead's number at most once an hour, so repeated form entries don't send repeated messages. If delivery updates show that it failed, the next one is sent.
- "Sent" in **Run history** means WhatsApp accepted the message, not that it arrived. Turn on [delivery updates](#see-if-messages-were-delivered) to see the result.
- Replies to automatic messages are not shown in the CRM. Say in your template how to reach the agent.

| Message in Run history | What to do |
| --- | --- |
| **The lead has not agreed to WhatsApp messages** | Nothing. The lead didn't tick the consent box. |
| **No valid phone number with a country code** | Set the **Default Country Code**, or correct the lead's number. |
| **WhatsApp access token is wrong or has expired** | Create a permanent token in Meta and save it in the settings. |
| **WhatsApp template not found or not approved** | Check the template in WhatsApp Manager, then click **Refresh templates** in the rule. |
| **The template has changed** | Open the rule, check each field and save it again. |
| **Meta has locked your WhatsApp Business account** | Check the account in Meta Business Support, and contact Meta if no reason is shown. |
| **Add a payment method in your Meta business account** | Add one in Meta's billing settings. |
