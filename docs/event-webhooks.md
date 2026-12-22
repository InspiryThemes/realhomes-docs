# Event Webhooks

!!! info "Important"

    **Event Webhooks** are introduced in **Easy Real Estate v3.2.0**. CRM events need **RealHomes CRM v1.1.0** or later.

An **Event Webhook** tells another app the moment something happens on your site. When a listing is published, a price drops, a form is sent or a CRM deal moves forward, RealHomes sends the details to a URL you choose. Apps like **Zapier**, **Make**, **n8n**, your CRM or your own code can then act on it: post to Slack, add a row to Google Sheets, send an email, update another system.

!!! tip "Event Webhooks or Form Webhook?"
    The older [Form Webhook](webhooks-zohocrm-zapier.md) sends **form entries only**, to one URL. Event Webhooks cover **listings, forms and the CRM**, can send to as many URLs as you like, are signed so the app can trust them, and retry when the app is down. Use Event Webhooks for anything new.

---

## Add a Webhook

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Miscellaneous</span> ➤ <span class="nav-step">Web Hooks</span> ➤ <span class="nav-step">Event Webhooks</span>

1. In the app you want to connect, create a webhook trigger and copy its URL. For example, in Make choose **Webhooks ➤ Custom webhook**, in Zapier choose **Webhooks by Zapier ➤ Catch Hook**.
2. In RealHomes, click **Add webhook**.
3. **Name** (optional): a label for you, such as `Zapier leads`.
4. **Delivery URL**: paste the URL from step 1. It must be a public `http` or `https` address.
5. **Format**: keep **RealHomes JSON** for Zapier, Make or your own code. Pick **Slack**, **Microsoft Teams**, **Discord** or **Google Chat** to post a readable message in that app instead (see [Chat Alerts](#chat-alerts)). A Slack, Teams, Discord or Google Chat URL selects its format for you.
6. **Events**: tick the events this app needs, or **All events, including ones added later**.
7. Keep **Active** ticked and click **Save webhook**.
8. Click **Send test** on the new webhook. The app receives a `ping` event and RealHomes shows whether it arrived.

Only administrators can see and manage webhooks.

### **Managing Webhooks**

Each webhook in the list shows its URL, its events, whether it is active and the result of the last delivery.

- **Edit**: change the name, URL, format or events, or untick **Active** to pause it without deleting it.
- **Send test**: send a `ping` event right away and see the result.
- **Deliveries**: the last 50 deliveries, with the time, event, attempt, result and details.
- **Delete**: stop sending and remove the webhook and its log.

---

## Chat Alerts

Send events straight to a team chat, with no Zapier or Make in between. Each message has a short title, the key details and a button or link to the listing or the CRM.

| Format | Where to get the Delivery URL |
| --- | --- |
| **Slack** | An Incoming Webhook for the channel (Slack app settings ➤ Incoming Webhooks). |
| **Microsoft Teams** | A Teams Workflow made from the template "Post to a channel when a webhook request is received". |
| **Discord** | Channel settings ➤ Integrations ➤ Webhooks ➤ New Webhook ➤ Copy Webhook URL. |
| **Google Chat** | Space ➤ Apps & integrations ➤ Webhooks ➤ Add webhook. |

Example message for a price change:

```text
📉 Price dropped: Cap de Nice Villa
$5,850,000 ➜ $4,850,000
Location: Nice
Type: Villa, For Sale
Rooms: 4 bed · 4 bath
View listing
```

!!! tip
    Add one webhook per channel. For example, send **form entries and CRM inquiries** to a sales channel, and **property events** to a listings channel.

Text typed by visitors in forms can't ping people (`@everyone`, `@here`) or add hidden links in the message.

---

## Events

| Event | Sent when |
| --- | --- |
| `property.published` | A property is published (also when a scheduled one goes live). |
| `property.updated` | A published property is changed. |
| `property.unpublished` | A published property is moved to draft, pending, private or trash. |
| `property.price_changed` | The price of a published property changes. Includes the old and new price. |
| `property.submitted` | A property is submitted for review (status **Pending**), for example from the frontend dashboard. |
| `property.deleted` | A property is permanently deleted. |
| `form.submitted` | The contact form, an agent or agency contact form, or a schedule a tour form is sent. |
| `lead.created`, `lead.updated` | A CRM lead is added or changed. |
| `inquiry.created`, `inquiry.updated` | A CRM inquiry is added or changed. |
| `deal.created`, `deal.updated` | A CRM deal is added or changed. |
| `deal.stage_changed` | A CRM deal moves to another stage, for example from **In Progress** to **Won**. |
| `task.created`, `task.updated` | A CRM task is added or changed. |

CRM events appear in the list only while **RealHomes CRM** is active.

!!! note "Property events wait a few seconds"
    `property.published`, `property.updated`, `property.unpublished` and `property.submitted` are sent about **10 seconds** after the save. The WordPress editor saves a property in more than one step, and waiting means the app gets **one** event with all the saved details instead of several half-finished ones. `property.price_changed` is sent right away.

!!! tip "How fast are deliveries?"
    Deliveries are sent in the background by WordPress's scheduler (WP-Cron), which runs when someone visits your site. On a quiet site a delivery may wait until the next visit. For instant deliveries, ask your host to run WP-Cron from a real server cron job every minute.

---

## What RealHomes Sends

Every delivery is a `POST` request with a JSON body. All events share the same envelope:

```json
{
  "event": "property.price_changed",
  "id": "13f75bd8-479e-4a33-8227-50a3045b3028",
  "created_at": "2026-12-18T11:21:22+00:00",
  "site": "https://your-site.com/",
  "data": {
    "property": {
      "id": 93,
      "title": "Cap de Nice Villa",
      "status": "publish",
      "link": "https://your-site.com/property/cap-de-nice-villa/",
      "api": "https://your-site.com/wp-json/ere/v1/properties/93",
      "author": 1,
      "reference": "RH-1020",
      "price": "4850000",
      "bedrooms": "4",
      "bathrooms": "4",
      "address": "Boulevard Maurice Maeterlinck 50, 06300 Nice, France",
      "lat": 43.694,
      "lng": 7.295,
      "types": ["Villa"],
      "statuses": ["For Sale"],
      "cities": ["Nice"],
      "agents": [68]
    },
    "old_price": "5850000",
    "new_price": "4850000",
    "direction": "down"
  }
}
```

| Field | Meaning |
| --- | --- |
| `event` | The event name. |
| `id` | A unique ID for this event. Use it to ignore an event you have already handled. |
| `created_at` | When it happened (UTC). |
| `site` | Your site address, useful when several sites send to one app. |
| `data` | The event details, see below. |

### **Event Data**

| Event | `data` contains |
| --- | --- |
| `property.published` | `property`, `previous_status` |
| `property.updated`, `property.submitted` | `property` |
| `property.unpublished` | `property`, `status` (the new status) |
| `property.price_changed` | `property`, `old_price`, `new_price`, `direction` (`up` or `down`) |
| `property.deleted` | `property` with `id` and `title` only |
| `form.submitted` | `form` (`contact_form`, `contact_form_over_slider`, `agent_agency_form` or `schedule_tour`), `fields` (what the visitor sent), `property` (when the form is on a property) |
| `lead.*` | `lead` |
| `inquiry.*` | `inquiry`, `lead`, `property` |
| `deal.*` | `deal` |
| `deal.stage_changed` | `deal`, `previous_stage`, `stage`, `lead` |
| `task.*` | `task` |
| `ping` | `webhook` (the webhook ID), sent by **Send test** |

To see a full delivery from your own site, point a webhook at a free inspection service such as [webhook.site](https://webhook.site), click **Send test**, then change a listing.

### **Headers**

| Header | Value |
| --- | --- |
| `X-RealHomes-Event` | The event name, such as `property.updated`. |
| `X-RealHomes-Delivery` | The event `id`. |
| `X-RealHomes-Timestamp` | When this request was signed (Unix time). |
| `X-RealHomes-Signature` | `sha256=` followed by the signature, see below. |

---

## Verify the Signature

Each webhook has its own **Signing secret**. Open the webhook with **Edit**, click **Show** to see it and **Copy** to copy it. RealHomes signs every request with it, so your app can be sure the request really came from your site and wasn't changed.

The signature is an HMAC-SHA256 of the timestamp, a dot and the raw request body, using the secret as the key:

```php
<?php
$secret    = 'your webhook secret';
$body      = file_get_contents( 'php://input' );
$timestamp = $_SERVER['HTTP_X_REALHOMES_TIMESTAMP'] ?? '';
$signature = $_SERVER['HTTP_X_REALHOMES_SIGNATURE'] ?? '';
$expected  = 'sha256=' . hash_hmac( 'sha256', $timestamp . '.' . $body, $secret );

if ( ! hash_equals( $expected, $signature ) || abs( time() - (int) $timestamp ) > 300 ) {
	http_response_code( 401 );
	exit;
}

$event = json_decode( $body, true );
// Handle $event['event'] and $event['data'] here.
http_response_code( 200 );
```

```javascript
// Node.js (Express): use the raw body, not the parsed JSON.
const crypto = require('crypto');

app.post('/realhomes', express.raw({ type: 'application/json' }), (req, res) => {
  const timestamp = req.get('X-RealHomes-Timestamp');
  const expected = 'sha256=' + crypto
    .createHmac('sha256', process.env.REALHOMES_SECRET)
    .update(timestamp + '.' + req.body)
    .digest('hex');

  const signature = req.get('X-RealHomes-Signature') || '';
  if (signature.length !== expected.length ||
      !crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected))) {
    return res.sendStatus(401);
  }

  const event = JSON.parse(req.body);
  res.sendStatus(200);
});
```

!!! warning "Keep the secret private"
    If a secret may have leaked, open the webhook and click **New secret**. The old secret stops working at once, so update your app with the new one.

No-code tools such as Make and Zapier don't need to check the signature. Keep their webhook URL private instead, because anyone who knows it can send data to it.

---

## Failed Deliveries and Retries

A delivery succeeds when the app answers with any `2xx` status within 10 seconds. Otherwise RealHomes tries again after **1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours** (6 attempts in total). Each attempt is listed in the webhook's **Deliveries** with the reason it failed, for example `404 Not Found` or `Operation timed out`.

- The `ping` from **Send test** is not retried.
- A paused or deleted webhook receives nothing, and its waiting retries are dropped.
- In rare cases an app may receive the same event twice. Use the event `id` to skip one it has already handled.

---

## For Developers

- Manage webhooks over the API at `/wp-json/ere/v1/webhooks` (administrators only). See the [REST API](rest-api.md) and its OpenAPI file.
- Every event also fires the WordPress actions `ere_event` and `ere_event_{name}` (dots become underscores, for example `ere_event_property_price_changed`), so a plugin can react without a webhook.
- RealHomes skips an event entirely when no webhook or `ere_event_{name}` listener wants it. A plugin that only listens to `ere_event` should return `true` from the `ere_event_wanted` filter.
- Change the wording of chat messages with the `ere_webhook_message` filter. It receives the message parts (`title`, `text`, `facts`, `link`, `label`) and the event payload.
- Change the property event delay with the `ere_property_event_delay` filter (seconds, `0` sends at the end of the request).
