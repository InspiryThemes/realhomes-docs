# RealHomes REST API

!!! info "Important"

    The **RealHomes REST API** is introduced in **Easy Real Estate v3.2.0**.

The RealHomes REST API lets other apps and services work with your listings. A mobile app, a portal feed, an import script or an automation tool (Zapier, Make, n8n) can:

- **Read** properties, agents, agencies, locations, types, statuses and features.
- **Add, update and delete** properties, with the same rules as your frontend dashboard.
- **Manage** [Event Webhooks](event-webhooks.md) (administrators only).

Every address starts with your site URL followed by `/wp-json/ere/v1/`, for example:

```
https://your-site.com/wp-json/ere/v1/properties
```

!!! tip "For developers"
    The complete reference is available as an OpenAPI file: <a href="../files/realhomes-rest-api-openapi.yaml" download>realhomes-rest-api-openapi.yaml</a>. Import it into Postman, Insomnia or any OpenAPI tool to get every request ready to try.

---

## Turn the REST API On or Off

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Miscellaneous</span> ➤ <span class="nav-step">Web Hooks</span>

### **RealHomes REST API**
Lets apps and services read and manage listings at `/wp-json/ere/v1/`. It is off until you turn it on, so enable it here before you connect an app or make your first request. (Default: Disable)

!!! note
    Turning the REST API off doesn't stop [Event Webhooks](event-webhooks.md), and administrators can still manage webhooks.

---

## Sign In: Application Passwords

Reading published listings, agents, agencies and terms needs no sign in. Anything else (drafts, adding or changing listings, webhooks) needs a WordPress **Application Password**. It is a separate password for one app, so you never share your real password and you can remove it at any time.

1. Go to **Dashboard ➤ Users ➤ Profile** (or edit the user the app should act as).
2. Scroll to **Application Passwords**.
3. Type a name such as `Listing sync` and click **Add New Application Password**.
4. Copy the password that appears. WordPress shows it only once.

The app sends the **username** and this **application password** with every request (HTTP Basic authentication):

```bash
curl -u "username:abcd efgh ijkl mnop qrst uvwx" \
  https://your-site.com/wp-json/ere/v1/properties?status=draft
```

!!! warning "Use HTTPS"
    Application Passwords only work on sites served over **https**. Treat each one like a password: don't paste it into public places, and revoke it from the user's profile when an app no longer needs it.

!!! tip "Give each app its own user"
    Create a user with the **Agent** role for an app that only adds and edits its own listings. It then gets exactly the rights an agent has in the frontend dashboard, nothing more.

### **What Each User Can Do**

| Action | Visitors | Agents and Agencies | Editors and Administrators |
| --- | --- | --- | --- |
| Read published listings, agents, agencies, terms | Yes | Yes | Yes |
| Read drafts and pending listings | No | Their own | All |
| Add listings | No | Yes, saved as **Pending** for review | Yes, any status |
| Update or delete listings | No | Their own | All |
| See the property's **private note** | No | Their own | All |
| Add new locations, types or features | No | No, existing terms only | Yes |
| Manage webhooks | No | No | Administrators |

Password protected listings are left out for anyone who can't manage them. When a property's map is hidden, its `location` is `null` for them too.

If your site sends edited properties back for review, a published listing that an agent changes through the API goes back to **Pending**, the same as in the dashboard.

---

## Properties

| Request | What it does |
| --- | --- |
| `GET /properties` | List properties |
| `GET /properties/{id}` | Get one property |
| `POST /properties` | Add a property |
| `PATCH /properties/{id}` | Update a property (send only the fields you change) |
| `DELETE /properties/{id}` | Move a property to the trash, or delete it for good with `?force=true` |

### **Search and Filter**

Add these to `GET /properties`:

| Parameter | Example | Notes |
| --- | --- | --- |
| `page`, `per_page` | `per_page=50` | Up to 100 per page. Totals are in the `X-WP-Total` and `X-WP-TotalPages` response headers. |
| `search` | `search=ocean` | Searches title and description. |
| `orderby`, `order` | `orderby=price&order=asc` | `date`, `modified`, `title` or `price`. |
| `status` | `status=draft` | `publish` (default), `pending`, `draft`, `private`, `future`. Needs sign in. |
| `types`, `statuses`, `cities`, `features` | `cities=miami,orlando` | Term IDs or slugs, separated by commas. |
| `min_price`, `max_price` | `max_price=900000` | |
| `min_bedrooms`, `min_bathrooms` | `min_bedrooms=3` | |
| `min_size`, `max_size` | `min_size=2000` | |
| `featured` | `featured=true` | |
| `agent`, `agency`, `author` | `agent=72` | |
| `parent` | `parent=120` | Sub-properties of a property. |
| `modified_after` | `modified_after=2026-12-01T00:00:00Z` | Only listings changed since then. Useful to keep another system in sync. |

```bash
curl "https://your-site.com/wp-json/ere/v1/properties?cities=miami&min_bedrooms=3&max_price=900000"
```

### **Add a Property**

```bash
curl -u "username:application password" \
  -H "Content-Type: application/json" \
  -X POST https://your-site.com/wp-json/ere/v1/properties \
  -d '{
    "title": "Villa Lumiere",
    "status": "publish",
    "price": 450000,
    "bedrooms": 4,
    "bathrooms": 3.5,
    "size": 3200,
    "size_postfix": "Sq Ft",
    "address": "1 Ocean Drive, Miami",
    "location": { "lat": 25.76, "lng": -80.19 },
    "types": ["Villa"],
    "statuses": ["for-sale"],
    "cities": ["Miami"],
    "features": ["Pool", "Garden"],
    "agents": [72],
    "images": [640, "https://example.com/photos/villa-1.jpg"]
  }'
```

The reply is the saved property with status `201 Created`.

### **Property Fields**

| Field | Type | Notes |
| --- | --- | --- |
| `title`, `content`, `excerpt` | text | `title` is required when adding. |
| `status` | text | `publish`, `pending`, `draft` or `private`. Users who can't publish get `pending`. |
| `price`, `old_price`, `price_prefix`, `price_postfix` | number / text | |
| `size`, `size_postfix`, `lot_size`, `lot_size_postfix` | number / text | |
| `bedrooms`, `bathrooms`, `garages`, `year_built` | number | |
| `reference` | text | The property ID shown on your site, such as `RH-1020`. |
| `address`, `location` | text / object | `location` is `{ "lat": 25.76, "lng": -80.19, "zoom": 14 }`. |
| `hide_map`, `featured` | true / false | With `hide_map` on, only users who can manage the property see its `location`. |
| `types`, `statuses`, `cities`, `features` | list | Term IDs, slugs or names. |
| `agents`, `agent_display`, `agency_id` | list / text / number | `agent_display`: `agent_info`, `my_profile_info` or `none`. |
| `featured_image`, `images`, `attachments` | media | A media library ID, or a public image URL that RealHomes downloads for you. |
| `floor_plans`, `videos`, `virtual_tour`, `additional_details` | list / text | Same content as the property editor. |
| `custom_fields` | object | Fields made with the [New Fields Builder](new-fields-builder.md), by field key. |
| `energy_class`, `energy_performance`, `epc_current`, `epc_potential` | text | |
| `label`, `label_color`, `tax`, `additional_fee` | text | |
| `parent_id` | number | Makes the property a sub-property of another one. |
| `private_note` | text | Only shown to users who can manage the property. |

!!! note
    Sending an empty value (`""` or `null`) for a field removes it from the property.

---

## Agents, Agencies and Terms

| Request | What it does |
| --- | --- |
| `GET /agents`, `GET /agents/{id}` | Published agents. Filter agents of one agency with `?agency=15`. |
| `GET /agencies`, `GET /agencies/{id}` | Published agencies. |
| `GET /terms/types` | Property types |
| `GET /terms/statuses` | Property statuses |
| `GET /terms/cities` | Property locations |
| `GET /terms/features` | Property features |
| `GET /terms/agent-locations`, `GET /terms/agency-locations` | Agent and agency locations |

Terms accept `hide_empty=true`, `parent` and `search`.

---

## Errors

Errors come back as JSON with a code, a message and an HTTP status:

```json
{
  "code": "rest_cannot_edit",
  "message": "You are not allowed to change this property.",
  "data": { "status": 403 }
}
```

| Status | Meaning |
| --- | --- |
| `400` | Something in the request is missing or not valid. The message says what. |
| `401` | Sign in is needed, or the username / application password is wrong. |
| `403` | Signed in, but this user may not do this. |
| `404` | The item doesn't exist, or this user can't see it. |

---

## Related

- [Event Webhooks](event-webhooks.md): get told the moment a listing changes.
- [RealHomes CRM API](realhomes-crm-api.md): leads, inquiries, deals, tasks and notes.
- [MCP Server](mcp-server.md): connect AI assistants such as Claude to your listings and CRM.
