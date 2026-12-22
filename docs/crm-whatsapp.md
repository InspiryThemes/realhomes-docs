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

## Set It Up Step by Step

1. [Get your details from Meta](#step-1-get-your-details-from-meta)
2. [Connect WhatsApp](#step-2-connect-whatsapp)
3. [Send yourself a test message](#step-3-send-yourself-a-test-message)
4. [Ask for consent on your forms](#step-4-ask-for-consent)
5. [Create a rule that sends messages](#step-5-create-a-rule)
6. [Try it with a real form](#step-6-try-it)
7. [See if messages were delivered](#step-7-see-if-messages-were-delivered) (optional)

---

## Step 1: Get Your Details from Meta

You need three values from your Meta account:

| Value | Where to find it |
| --- | --- |
| **Phone Number ID** | In your Meta app, on the WhatsApp **API Setup** page, beside your number. |
| **WhatsApp Business Account ID** | On the same page. Meta may call it **Messaging account ID**. |
| **Access token** | In Meta **Business Settings** ➤ **System users**. Select or add a system user, use **Assign assets** to give it full control of your app and your WhatsApp account, then click **Generate token**. Choose the longest expiry offered, and the permissions `whatsapp_business_messaging` and `whatsapp_business_management`. |

The token on the **API Setup** page is temporary and stops working after about a day. It's fine for a first test, but use a system user token on a live site.

!!! tip
    To try this feature before adding your own number, use the test number Meta gives your app. It can only message numbers you have added and confirmed as recipients on the **API Setup** page.

---

## Step 2: Connect WhatsApp

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">WhatsApp</span>

1. Set **Default Country Code**, such as `1` for the US or `44` for the UK. It is added to phone numbers typed without a country code.
2. Under **Automatic Messages**, paste the **Phone Number ID**. This is not the phone number itself.
3. Paste the **WhatsApp Business Account ID**.
4. Paste the **Access Token**.
5. Save the settings and reload the page.
6. Click **Check connection** at the bottom of the screen.

You'll see your business name, your number and how many approved templates you can use.

!!! note
    Keep the access token private. It can also be set in `wp-config.php`, which keeps it out of the database:

    ```php
    define( 'REALHOMES_CRM_WHATSAPP_TOKEN', 'your-token' );
    ```

---

## Step 3: Send Yourself a Test Message

1. After **Check connection**, choose a **Template**.
2. In **Send a test to**, enter your own number with its country code, such as `+1 305 555 0102`.
3. Click **Send test message**.

The message should reach your phone within a few seconds. Any blanks in the template are filled with the word "Test". If it doesn't arrive, see [Troubleshooting](#troubleshooting).

---

## Step 4: Ask for Consent

People must agree before you message them on WhatsApp. Once WhatsApp is connected, you can add an optional checkbox to your contact, agent, inquiry and schedule a tour forms. It is never ticked in advance.

In the same **WhatsApp** settings, set **Consent Checkbox on Forms** to **Show** and save.

| Setting | What it does |
| --- | --- |
| **Consent Checkbox on Forms** | Shows or hides the checkbox. (Default: Hide) |
| **Consent Text** | The text beside it, for example "Send me updates about my inquiry on WhatsApp." |

To check it, open a property page and look for the checkbox in the agent form.

!!! note
    On forms built with the **RH: Inquiry Form** Elementor widget, the checkbox appears with the **GDPR Agreement & Recaptcha** field. Add that field to the form if it isn't there.

The date a lead agreed is shown as **WhatsApp Consent** in the lead's details. Leads without consent never get an automatic message. If someone agrees by phone or in person, edit the lead and tick **The lead agreed to WhatsApp messages**. Untick it when they ask you to stop.

---

## Step 5: Create a Rule

This example thanks each buyer right after they send an inquiry.

1. Go to <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">Automations</span>.
2. Click **Add rule** and type a **Rule name**, such as `Thank the buyer on WhatsApp`. To add the message to a rule you already have, such as **Speed to lead**, click **Edit** on it instead and go to step 5.
3. Under **When**, choose **A new inquiry arrives**.
4. Leave **Only if** empty to message every buyer who agreed.
5. Under **Then**, click **Add action** and choose **Send a WhatsApp message**. In a new rule, you can change the first action instead.
6. Under **Send to**, choose **The lead**. To message the agent instead, choose **The agent**. The **WhatsApp Number** on the agent's profile is used, then the mobile number.
7. Choose a **Template**. Its text is shown, with a field for each blank such as `{{1}}`.
8. Check the fields. They are filled with likely [placeholders](crm-automations.md#placeholders), such as `{lead_name}` and `{property_title}`, and you can change them.
9. Click **Save rule** and make sure the switch beside it is on.

If you've just had a template approved, click **Refresh templates** to see it.

**Example template** for this rule, to create in WhatsApp Manager:

```text
Hi {{1}}, thank you for your inquiry about {{2}}. {{3}} will contact you shortly.
```

Fill its fields with `{lead_name}`, `{property_title}` and `{agent_name}`.

### **Which templates work**

Templates with text, a text or image header, a footer, quick replies, phone buttons and link buttons. An image header uses the property's featured image, which must be a JPG or PNG. Templates with video, documents, carousels, login codes or other special buttons are not listed.

For a link button that opens the property, set its URL in Meta to your site address followed by `{{1}}`, such as `https://example.com/{{1}}`, and fill the field with `{property_link}`.

---

## Step 6: Try It

1. Open a property page in a private browser window.
2. Fill in the agent form with **your own** mobile number.
3. Tick the WhatsApp checkbox and send the form.
4. Check your phone for the message.
5. Go to <span class="nav-step">CRM</span> ➤ <span class="nav-step">Automations</span> and click **Refresh** beside **Run history**. The newest run shows that the message was sent, or why it wasn't.

To test again within an hour, use another number. The same message isn't sent twice to one number within an hour.

---

## Step 7: See If Messages Were Delivered

Without this step, **Run history** shows only that WhatsApp accepted a message. Turn on **Delivery Updates** and it also shows if the message was delivered, read or failed, with the reason.

!!! note
    Meta can only send updates to a public site with a valid HTTPS certificate, so this doesn't work on a local site.

1. In your Meta app, open **App settings** ➤ **Basic** and copy the **App Secret**.
2. Go to <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">WhatsApp</span>, paste it in **App Secret** and save.
3. Copy the **Callback URL** and **Verify Token** shown under it.
4. In your Meta app, open the **Configuration** page of the WhatsApp settings, paste both values and save.
5. On the same page, subscribe to the **messages** field.
6. Back in RealHomes, click **Check connection**, then send a test message. The result usually appears on the screen within a few seconds, but can take a minute or more.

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
- "Sent" in **Run history** means WhatsApp accepted the message, not that it arrived. Turn on [delivery updates](#step-7-see-if-messages-were-delivered) to see the result.
- To stop all automatic messages, switch off the rules that send them, or clear the **Access Token**.
- Replies to automatic messages are not shown in the CRM. Say in your template how to reach the agent.

---

## Troubleshooting

| Message | What to do |
| --- | --- |
| **The lead has not agreed to WhatsApp messages** | Nothing. The lead didn't tick the consent box. |
| **No valid phone number with a country code** | Set the **Default Country Code**, or correct the lead's number. |
| **WhatsApp access token is wrong or has expired** | Create a permanent token in Meta and save it in the settings. |
| **This number got the same message within the last hour** | Nothing. Repeats are held back for an hour. |
| **WhatsApp template not found or not approved** | Check the template in WhatsApp Manager, then click **Refresh templates** in the rule. |
| **The template has changed** | Open the rule, check each field and save it again. |
| **Meta has locked your WhatsApp Business account** | Check the account in Meta Business Support, and contact Meta if no reason is shown. |
| **Add a payment method in your Meta business account** | Add one in Meta's billing settings. |
| **The agent has no WhatsApp or mobile number** | Add a number with its country code to the agent's profile. |

**The message shows as sent but doesn't arrive.** WhatsApp accepted it, then couldn't deliver it. Turn on [delivery updates](#step-7-see-if-messages-were-delivered) to see the reason, or check your account in Meta's WhatsApp Manager. With a Meta test number, also check that the phone is in your list of recipients.

**The checkbox isn't on the form.** Check that the three connection values are saved and **Consent Checkbox on Forms** is set to **Show**. If you use a caching plugin, clear the cache.
