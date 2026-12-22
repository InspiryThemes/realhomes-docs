# CRM Automations

!!! info "Important"

    **CRM Automations** are introduced in **RealHomes CRM v1.1.0** and need **Easy Real Estate v3.2.0** or later.

**CRM Automations** work your leads for you. Each rule says **when** it runs, **which** items it applies to, and **what** to do: send an inquiry to the right agent, create a follow-up task, remind an agent who hasn't replied, or post a won deal in your team chat. Rules run on their own, day and night, so no lead waits for someone to notice it.

---

## Open Automations

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">CRM</span> ➤ <span class="nav-step">Automations</span>

The screen has three parts: **Start from a recipe**, **Your rules** and **Run history**. Only administrators can see and change automations.

---

## Start from a Recipe

Recipes are ready-made rules for the jobs most agencies need. Click **Add** on a recipe and its rules appear under **Your rules**, switched on. You can change or switch off any of them afterwards.

If your site uses its own names for deal stages or task statuses, **Deal won** and **Overdue task reminder** may be added switched off. Edit **Deal won** and pick your winning stage, or list your finished statuses in **CRM ➤ Tasks Settings ➤ Finished Task Statuses**, then switch the rule on.

| Recipe | What it does |
| --- | --- |
| ⚡ **Speed to lead** | When an inquiry arrives, it is assigned to the listing agent, the agent gets an email with the buyer's details, a **Call back** task due today is created, and a chat alert is posted. |
| ⏰ **Never lose a lead** | Adds two rules. If an inquiry is still **New** after 24 hours, the agent gets a reminder and a note is added to the inquiry. After 48 hours, the site admin is told. |
| 🔄 **Fair lead sharing** | Each new lead goes to the next agent in turn, and that agent gets an email. |
| 🎉 **Deal won** | When a deal moves to **Won**, a **Collect documents** task due in two days is created, a note is added to the deal and a celebration is posted in your team chat. |
| 📌 **Overdue task reminder** | When a task passes its due date and isn't done, the agent (or the site admin) gets an email. |

!!! tip
    The chat alerts in **Speed to lead** and **Deal won** use the first Slack, Microsoft Teams, Discord or Google Chat webhook on your site. Add one first in [Event Webhooks](event-webhooks.md#chat-alerts) if you'd like these alerts. Without one, the recipes are added without the chat step.

!!! note
    If that webhook also has the events **CRM inquiry added**, **CRM lead added**, **CRM task added** or **Contact, agent or tour form sent** ticked, one inquiry posts several messages in your chat. To get a single alert, untick them in [Event Webhooks](event-webhooks.md) and let the rule send it. A webhook needs at least one event, so keep one you want, such as **Property price changed**.

### **Quick start**

1. Click **Add** on **Speed to lead**.
2. Open a property page in a private browser window and send the agent form with a test name.
3. Come back, click **Refresh** beside **Run history** and check the result.
4. Open the CRM to see the assigned lead and the new task.
5. Delete the test lead, inquiry and task when you're done.

---

## Build Your Own Rule

Click **Add rule**, type a **Rule name** that tells you what it does, and fill in the three steps.

### **1. When**

Choose what starts the rule:

| Trigger | Runs when |
| --- | --- |
| A new inquiry arrives | An inquiry is added from a property, agent or contact form, the CRM screens or the API. |
| A new lead is added | A new lead is added in any of the same ways. |
| An inquiry is still new after some hours | An inquiry still has its first status (for example **New**) after the hours you set. |
| A lead is still new after some hours | The same for leads. |
| A deal moves to a stage | A deal moves to the stage you pick, or to any stage. |
| A task becomes overdue | A task's due date has passed and its status isn't one of your **Finished Task Statuses** in **CRM ➤ Tasks Settings** (**Completed**, **Cancelled** and **Failed** by default). |
| A property is published | A listing goes live. |
| A property price changes | A listing's price goes up or down. |

The timed triggers are checked every 15 minutes, and each item is handled once per rule. They only count items added after the rule is switched on, so switching on a rule never sends a pile of old reminders.

### **2. Only if** (optional)

Leave this empty to run the rule for every item, or click **Add condition** so it runs only for some. All conditions must match.

| Condition | Example |
| --- | --- |
| Property location | **Property location** is `Miami` |
| Property type | **Property type** is `Villa` |
| Property status | **Property status** is `For Rent` |
| Property price | **Property price** is at least `1000000` |
| Lead source, type or status | **Lead source** contains `Facebook` |
| Inquiry type | **Inquiry type** is `Purchase` |
| Agent | **Agent** is `Sophie Laurent` |
| Deal value | **Deal value** is at least `500000` |
| Task priority | **Task priority** is `High` |

Text is matched without caring about capital letters. Property conditions use the property the inquiry was sent from.

### **3. Then**

Choose an action and fill in its fields. Click **Add action** to add more. They run in order.

| Action | What it does |
| --- | --- |
| **Assign to an agent** | Sets the lead's **Assigned Agent**, shown in the CRM leads list and lead details. Choose **The property agent, or the next agent below** (falls back to your list when the property has no agent), **The next agent below, in turn**, or **Always the first agent below**. |
| **Create a task** | Adds a task with a title, description, priority, type and due date (in days, `0` for today), linked to the lead and agent. |
| **Change a status** | Changes the status of the lead or inquiry, or the stage of the deal. |
| **Add a note** | Adds a note to the lead, inquiry, deal or task. |
| **Send an email** | Emails the agent (or the site admin when there is no agent), the site admin, or addresses you type. |
| **Send a chat alert** | Posts a message through one of your [Event Webhooks](event-webhooks.md). The first line is the bold title. |
| **Send a WhatsApp message** | Sends one of your approved WhatsApp templates to the lead or the agent. Connect WhatsApp first, see [Automatic WhatsApp Messages](crm-whatsapp.md). |

Click **Save rule**. The rule appears under **Your rules** and starts working at once.

### **Change, pause or delete a rule**

- **Switch:** turns the rule off and on without deleting it.
- **Edit:** opens the rule so you can change it. Click **Save rule** when you're done, or **Cancel** to leave it as it was.
- **Delete:** removes the rule. Its run history stays.

### **Placeholders**

Task titles, notes, emails and chat messages can include details of the item. Click a placeholder under the rule to insert it where your cursor is.

| Placeholder | Becomes |
| --- | --- |
| `{lead_name}`, `{lead_email}`, `{lead_phone}`, `{lead_source}` | The lead's details |
| `{whatsapp_link}` | A link that opens a WhatsApp chat with the lead, with your message already written |
| `{message}` | The inquiry or lead message |
| `{property_title}`, `{property_link}`, `{property_price}` | The property |
| `{old_price}`, `{new_price}` | The prices before and after a price change |
| `{agent_name}`, `{agent_email}` | The assigned agent |
| `{deal_title}`, `{deal_stage}`, `{previous_stage}`, `{deal_value}` | The deal |
| `{task_title}`, `{task_due}` | The task |
| `{hours}` | The hours set on a timed rule |
| `{site_name}`, `{crm_link}` | Your site name and a link to the CRM |

When an inquiry has no property or no agent, `{property_title}` becomes "a property" and `{agent_name}` becomes "team". If a lead has no usable phone number, the line holding `{whatsapp_link}` is left out.

Chat alerts about leads, inquiries and tasks get their own **Reply on WhatsApp** link, so you don't need to add the placeholder there. See [Reply on WhatsApp](realhomes-crm.md#step-7-reply-to-leads-on-whatsapp) for the settings.

**Example:** a rule that sends every villa inquiry in Miami straight to one agent.

1. **When:** A new inquiry arrives.
2. **Only if:** Property type is `Villa`, and Property location is `Miami`.
3. **Then:** Assign to an agent, **Always the first agent below**, tick the agent. Then **Send an email** to the agent with the subject `New villa inquiry: {property_title}`.

---

## Run History

**Run history** lists the last 50 times a rule ran: when, which rule, which lead, inquiry, deal, task or property, and what was done, for example `Assigned to Sophie Laurent · Email sent to sophie@… · Task "Call back Anna" created`.

| Result | Meaning |
| --- | --- |
| **Done** | Every action worked. |
| **Partly done** | Some actions worked. The details say which didn't, for example `No agent email`. |
| **Failed** | No action worked. |

If you turn on [WhatsApp delivery updates](crm-whatsapp.md#step-7-see-if-messages-were-delivered), each WhatsApp message also shows as delivered, read or failed. A message that fails later changes the run to **Partly done**.

Click **Refresh** to see new runs. History is kept for 90 days.

!!! note
    Emails are sent with your site's normal email setup. If agents don't receive them, check that your site can send email, for example with an SMTP plugin.

---

## For Developers

- Rules can be managed with the [CRM API](realhomes-crm-api.md#automations).
- Filters: `realhomes_crm_automation_triggers`, `realhomes_crm_automation_recipes` and `realhomes_crm_automation_done_statuses` (task statuses that count as finished).
- Action: `realhomes_crm_automation_ran` fires after each run with the run record, the rule and the item.
