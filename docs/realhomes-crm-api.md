# RealHomes CRM API

!!! info "Important"

    The **RealHomes CRM API** is introduced in **RealHomes CRM v1.1.0** and needs **Easy Real Estate v3.2.0** or later.

The CRM API lets other apps work with your [RealHomes CRM](realhomes-crm.md) data: send leads from a landing page or an ad platform, copy deals into a spreadsheet, or create tasks from another tool.

Every address starts with your site URL followed by `/wp-json/realhomes-crm/v1/`, for example:

```
https://your-site.com/wp-json/realhomes-crm/v1/leads
```

!!! tip "For developers"
    The complete reference is available as an OpenAPI file: <a href="../files/realhomes-crm-api-openapi.yaml" download>realhomes-crm-api-openapi.yaml</a>. Import it into Postman, Insomnia or any OpenAPI tool.

---

## Before You Start

- The CRM API is on whenever the [RealHomes REST API](rest-api.md#turn-the-rest-api-on-or-off) is on.
- CRM data is private, so **only administrators** can use the CRM API. Every request must be signed in with an administrator's [Application Password](rest-api.md#sign-in-application-passwords).

```bash
curl -u "admin:abcd efgh ijkl mnop qrst uvwx" \
  https://your-site.com/wp-json/realhomes-crm/v1/leads
```

!!! warning
    An administrator's application password can read and change all CRM data. Keep it only in tools you trust and revoke it when you no longer need it.

---

## Endpoints

| Resource | Addresses |
| --- | --- |
| Leads | `/leads`, `/leads/{id}` |
| Inquiries | `/inquiries`, `/inquiries/{id}` |
| Deals | `/deals`, `/deals/{id}` |
| Tasks | `/tasks`, `/tasks/{id}` |
| Notes | `/notes`, `/notes/{id}` |

Each one supports:

| Request | What it does |
| --- | --- |
| `GET /leads` | List items, newest first |
| `POST /leads` | Add an item |
| `GET /leads/{id}` | Get one item |
| `PATCH /leads/{id}` | Change an item (send only the fields you change). Not available for notes. |
| `DELETE /leads/{id}` | Delete an item |

### **Search and Filter**

| Parameter | Works on | Example |
| --- | --- | --- |
| `page`, `per_page` | All | `per_page=50` (up to 100). Totals are in the `X-WP-Total` and `X-WP-TotalPages` headers. |
| `order` | All | `asc` or `desc` (default). |
| `search` | All | Searches names, email, phone and message for leads, the message for inquiries, title and description for deals and tasks, and the text of notes. |
| `after` | All | `after=2026-12-01T00:00:00Z`, only items added after that time. |
| `status`, `type`, `source`, `email` | Leads | `status=New` |
| `lead_id`, `property_id`, `status`, `type` | Inquiries | `lead_id=12` |
| `lead_id`, `agent_id`, `deal_stage` | Deals | `deal_stage=Won` |
| `status`, `priority`, `type` | Tasks | `priority=High` |
| `related_item_id`, `type` | Notes | `type=deal&related_item_id=4` |

---

## Leads

**Required:** `email`.

Fields: `name_prefix`, `display_name`, `first_name`, `last_name`, `email`, `mobile`, `home_phone`, `work_phone`, `address`, `city`, `state`, `country`, `zipcode`, `type`, `status`, `source`, `source_url`, `x_url`, `facebook_url`, `linkedin_url`, `message`, `private_note`.

```bash
curl -u "admin:application password" \
  -H "Content-Type: application/json" \
  -X POST https://your-site.com/wp-json/realhomes-crm/v1/leads \
  -d '{
    "first_name": "Maria",
    "last_name": "Lopez",
    "email": "maria@example.com",
    "mobile": "+1 305 555 0101",
    "source": "Facebook Ads",
    "message": "Looking for a 3 bedroom home in Miami."
  }'
```

When a field is left out, RealHomes fills it in:

- `status` and `type` get the first value from your CRM settings (for example **New** and **Prospect**).
- `display_name` is made from the first and last name, or the email.
- `source` is set to **REST API**.

---

## Inquiries

**Required:** `lead_id` (an existing lead).

Fields: `lead_id`, `property_id`, `inquired_user_id`, `inquired_user_type`, `message`, `private_note`, `status`, `type`.

When `property_id` is given, the inquiry stores that property's details (type, location, price, bedrooms and so on), just like an inquiry made from the property page.

---

## Deals

**Required:** `title`.

Fields: `title`, `description`, `lead_id`, `agent_id`, `deal_stage`, `estimated_value`, `probability`, `last_step`, `last_step_date`, `next_step`, `next_step_date`.

`deal_stage` defaults to the first stage in your CRM settings. To move a deal forward:

```bash
curl -u "admin:application password" \
  -H "Content-Type: application/json" \
  -X PATCH https://your-site.com/wp-json/realhomes-crm/v1/deals/4 \
  -d '{ "deal_stage": "Won" }'
```

---

## Tasks

**Required:** `title`.

Fields: `title`, `description`, `due_date` (`YYYY-MM-DD`), `priority`, `status`, `type`. Empty `priority`, `status` and `type` get the first value from your CRM settings.

---

## Notes

**Required:** `type` (`lead`, `inquiry`, `deal` or `task`), `related_item_id` (the ID of that item) and `note`.

```bash
curl -u "admin:application password" \
  -H "Content-Type: application/json" \
  -X POST https://your-site.com/wp-json/realhomes-crm/v1/notes \
  -d '{ "type": "deal", "related_item_id": 4, "note": "Client accepted the offer." }'
```

Notes can be added, read and deleted, but not changed.

---

## CRM Events

Leads, inquiries, deals and tasks also send [Event Webhooks](event-webhooks.md) when they are added or changed, from the CRM screens, the website forms or this API:

`lead.created`, `lead.updated`, `inquiry.created`, `inquiry.updated`, `deal.created`, `deal.updated`, `deal.stage_changed`, `task.created`, `task.updated`.

For example, `deal.stage_changed` can email the team or post in Slack when a deal is **Won**.

---

## Errors

| Status | Code | Meaning |
| --- | --- | --- |
| `400` | `rest_crm_missing_field` | A required field is missing or empty. |
| `400` | `rest_crm_invalid_email` | The email address is not valid. |
| `400` | `rest_crm_invalid_lead`, `rest_crm_invalid_property`, `rest_crm_invalid_related_item` | The lead, property or item it points to doesn't exist. |
| `401` / `403` | `rest_forbidden` | Not signed in, or the user isn't an administrator. |
| `404` | `rest_crm_not_found` | No item with this ID. |
