# Slack Alerts with Make

This guide sends a Slack message every time a property price changes on your site, like this:

> 🏠 Cap de Nice Villa is now 4,850,000 https://your-site.com/property/cap-de-nice-villa/

It uses [Event Webhooks](event-webhooks.md) and two free accounts: **Slack** (any plan) and **Make** (make.com, free plan). The same steps work for new listings, form entries or CRM deals; only the event and the message change.

**How it works:** RealHomes sends the event to Make, Make picks the fields you want and turns them into a Slack message, and Slack posts it in your channel. Make is needed in the middle because Slack only accepts messages in its own format.

---

## Step 1: Create a Slack Incoming Webhook

1. Open [api.slack.com/apps](https://api.slack.com/apps), click **Create New App** and choose **From scratch**.
2. Name it (for example `RealHomes`), pick your workspace and click **Create App**.
3. In the left menu open **Incoming Webhooks** and turn **Activate Incoming Webhooks** on.
4. Click **Add New Webhook**, choose the channel for the alerts and click **Allow**.
5. Copy the **Webhook URL**. It starts with `https://hooks.slack.com/services/`.

!!! warning "Keep the Slack URL private"
    Anyone who has this URL can post in your channel. Don't share it or put it on a public page. If it leaks, remove it on the same Slack page and add a new one.

---

## Step 2: Catch the RealHomes Event in Make

1. In Make, click **Create a new scenario**.
2. Click the big **+**, search for **Webhooks** and choose **Custom webhook**.
3. Click **Create a webhook**, name it `RealHomes` and click **Save**.
4. Click **Copy address to clipboard**. Leave this window open: Make now waits for a first event so it can learn the fields.

---

## Step 3: Add the Webhook in RealHomes

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Miscellaneous</span> ➤ <span class="nav-step">Web Hooks</span> ➤ <span class="nav-step">Event Webhooks</span>

1. Click **Add webhook**.
2. **Name**: `Slack price alerts`.
3. **Delivery URL**: paste the Make address from Step 2.
4. **Events**: tick **Property price changed** only.
5. Click **Save webhook**.

### **Teach Make the Property Fields**

Make learns the fields from the first event it receives, so send it a real price change:

1. In Make, open the **Webhooks** module and make sure it says it is waiting for data. If not, click **Redetermine data structure** (or **Detect new values**).
2. In WordPress, edit any published property, change its price and click **Update**.
3. Open any page of your site, wait about 10 seconds and open another page. This lets WordPress send the event.
4. Make shows that values were detected. Click **Save**.

!!! tip "Make shows only event, id, created_at, site and data?"
    That's correct: the property details are **inside** `data`. You'll see them in the next step when you open the field list and expand **data ➤ property**.

---

## Step 4: Send the Message to Slack

1. In Make, hover over the right side of the Webhooks module and click **Add another module**.
2. Search for **HTTP** and choose **Make a request**.
3. Fill it in:
    - **URL**: your Slack webhook URL from Step 1.
    - **Method**: `POST`
    - **Authentication type**: `No authentication` (the Slack URL already contains its key).
    - **Body content type**: `Custom`
    - **Content type value**: `application/json`
    - **Body content**: build the message, see below.
4. Click **Save**.

### **Build the Message**

Click inside **Body content** and type the text. Where a property detail should go, don't type it: click it in the field panel that opens, under **data ➤ property**.

```
{"text": "🏠 [title] is now [price] [link]"}
```

Here `[title]`, `[price]` and `[link]` stand for the purple field chips you click in. Leave a space before each chip.

!!! tip "Add commas to the price"
    Instead of the plain **price** chip, type `{{formatNumber(`, click **price**, then type `; 0; "."; ",")}}`. `4850000` becomes `4,850,000`.

!!! tip "Show the old and the new price"
    The price event also has **data ➤ old_price** and **data ➤ new_price**, for messages like *Cap de Nice Villa: 5,850,000 ➤ 4,850,000*.

---

## Step 5: Test and Turn It On

1. In Make, click **Run once**.
2. In WordPress, change a property price again, click **Update** and open a page of your site.
3. The message appears in your Slack channel. In Make, click the small bubble on each module to see what went in and out.
4. Turn the scenario **ON** (the switch in the bottom toolbar) so it runs by itself from now on.

---

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Nothing arrives in Make | In RealHomes, open the webhook's **Deliveries**. A `200` means Make received it. If nothing is listed, open a page of your site so WordPress can send it. |
| Make received it but Slack shows nothing | Click the bubble on the **HTTP** module. `invalid_payload` means the Body content isn't valid JSON (often a missing `"}` or quote). `no_service` or `404` means the Slack URL is wrong or was removed. |
| Field list has no **property** | Make learned the fields from a test `ping`. Repeat **Teach Make the Property Fields**. |
| Two messages for one change | The RealHomes webhook listens to more than one event (for example **All events** sends both the price change and the update). Tick only the events you want. |
| Make shows "Unprotected webhook" | Normal for this setup. Keep the Make address private, or click **Mute**. |

---

## More Alerts

Use the same steps with other events. A few message ideas:

| Event | Message |
| --- | --- |
| Property published | `🆕 New listing: [title] [price] [link]` |
| Contact, agent or tour form sent | `📩 New [form] from [fields: name] ([fields: email])` |
| CRM deal moved to another stage | `🤝 [deal: title] moved from [previous_stage] to [stage]` |

To handle several events in one scenario, tick them all on the RealHomes webhook and add a **Router** in Make with a filter on **event** for each message.
