# MCP Server

!!! info "Important"

    The **MCP Server** is introduced in RealHomes {== **v5.2.0** ==} (Easy Real Estate **v3.2.0**, RealHomes CRM **v1.1.0**).

The **MCP Server** connects AI assistants such as **ChatGPT**, **Claude**, **Cursor** and **VS Code** to your website. Once connected, you can work with your listings and CRM by simply asking, for example:

- *Which properties for sale have 4 or more bedrooms? Show the price of each.*
- *Tell me everything about the Cap den Nice Villa.*
- *Which CRM leads have the status New?*
- *Create a draft property: 2 bedroom apartment for rent in Miami, 2,400 monthly, 1,050 sq ft.*
- *Add a task to call John Smith tomorrow and mark his lead as Contacted.*

The assistant reads your real data and makes changes for you, so you don't have to open WordPress for every small job.

MCP (Model Context Protocol) is the open standard AI assistants use to connect to other apps.

---

## What Assistants Can Do

### **Properties**

| Read | Change |
| --- | --- |
| Search properties by keyword, type, status, city, features, price, bedrooms, bathrooms, size, agent or agency | Add a property, always saved as a **draft** |
| Get every detail of one property | Update a property's title, description, price, size, rooms, address, location, terms, agents, images and additional details |
| List agents and agencies | |
| List property types, statuses, cities and features | |

### **CRM** (RealHomes CRM plugin)

| Read | Change |
| --- | --- |
| List and search leads, inquiries, deals, tasks and notes | Add leads, deals, tasks and notes |
| Get every detail of one lead, inquiry, deal or task | Update leads, inquiries, deals and tasks, for example their status, stage or agent |

**Assistants can never publish or delete anything.** New properties are saved as drafts for you to review and publish. Updating a property never publishes it. If your site reviews edited properties, a published property that an agent changes goes back to **Pending**.

---

## Before You Start

- **WordPress 6.9 or later.** The MCP Server uses the Abilities API added in WordPress 6.9.
- **RealHomes REST API turned on**, in **Settings ➤ Miscellaneous ➤ Web Hooks**. It is off by default. See [REST API](rest-api.md).
- **HTTPS.** Web apps such as ChatGPT and claude.ai only connect to sites served over **https**, and WordPress offers Application Passwords only on **https** sites too.
- **A public website** for ChatGPT and claude.ai. They connect from the internet, so they can't reach a site that only runs on your computer.

---

## MCP Server Settings

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">AI</span> ➤ <span class="nav-step">MCP Server</span>

![MCP Server settings](images/mcp-server/mcp-server-settings.png)

### **MCP Server**
Turn the server on or off. When it is off, no assistant can connect. (Default: Disable)

### **Allowed Actions**
- **Read only** – assistants can search and read, but can't add or change anything.
- **Read and edit** – assistants can also add draft properties, update property details and add or update CRM records.

(Default: Read and edit)

### **Sign In From Web Apps**
Lets people connect apps such as ChatGPT and claude.ai by logging in to your website and clicking **Allow**, with no Application Password. Turn it off if you only want assistants that use Application Passwords. (Default: Enable)

Click **Save Changes**.

---

## Who Can Do What

Every person connects with their **own WordPress account**, and the assistant can only do what that account can do:

- **Administrators** can work with every property and with the CRM.
- **Agents, owners and other users** can search published properties, and add or update **their own** properties when their role allows it. They don't see the CRM tools.
- **CRM tools** are available only to users who can manage the CRM (administrators).

So connect each assistant with the account of the person using it, and never share an administrator's Application Password with others.

---

## Connect ChatGPT, claude.ai and Other Web Apps

Apps that support **custom MCP connectors** sign in through your website, so there is no password to copy.

1. Copy the **Server address** from **Settings ➤ AI ➤ MCP Server**, for example `https://yoursite.com/wp-json/ere/v1/mcp`.
2. In the app, add a custom connector and paste the server address.
3. The app opens your website. Log in if asked, check what the app will be able to do, and click **Allow**.

You are sent back to the app, which is now connected with your account and your permissions.

### **Disconnect an App**

Go to **Dashboard ➤ Users ➤ Profile** and scroll to **Connected AI Apps**. It lists every app you allowed, with the date it connected and when it was last used. Click **Disconnect** to cut off an app straight away. Administrators can also disconnect apps from another user's profile.

---

## Connect With an Application Password

Use this for **Claude Code**, **Claude Desktop**, **Cursor**, **VS Code** and other apps that send a sign-in header instead of opening your website.

### **Step 1: Create an Application Password**

1. Go to **Dashboard ➤ Users ➤ Profile**.
2. Scroll to **Application Passwords**.
3. Type a name such as `Claude` and click **Add Application Password**.
4. Copy the password that appears, for example `abcd EFGH 1234 ijkl MNOP 5678`. WordPress shows it only once.

The Application Password is **generated by WordPress**. Your normal login password does not work here.

### **Step 2: Build the Setup Code**

Go back to **Settings ➤ AI ➤ MCP Server**. Below the settings, **Connect an AI assistant** shows your server address and builds the setup code for you.

![Connect an AI assistant](images/mcp-server/mcp-server-connect.png)

1. **WordPress username** – the name you log in with, for example `admin`. Not the name you gave the Application Password.
2. **Application Password** – paste the password from Step 1.
3. Click **Test connection**. It should say **Connected**. If it says *The username or Application Password is wrong*, check both fields.
4. Copy the setup code for your assistant.

The username and password stay in your browser to build the code, and are not saved.

!!! warning "Keep the setup code private"
    The setup code contains your sign-in. Anyone who has it can act as your user, so don't share it or paste it into public places. To cut off an assistant, revoke its Application Password in your profile.

### **Step 3: Add the Code to Your Assistant**

**Claude Code**

Run the **Claude Code** command in your terminal, then check the connection with `claude mcp list`. It should show `realhomes: ... ✓ Connected`. Start `claude` in the same folder and ask your first question.

**Claude Desktop**

Paste the **Claude Desktop** code into Claude Desktop's `claude_desktop_config.json` file, save it and restart Claude Desktop. This code needs [Node.js](https://nodejs.org/) installed on your computer.

**Cursor**

Paste the **Cursor** code into Cursor's `mcp.json` file and save it.

**VS Code and other assistants**

Any assistant that supports MCP over HTTP can connect. Use the server address shown on the settings page and send this header with every request:

```
Authorization: Basic YOUR_KEY
```

`YOUR_KEY` is the key shown in the setup code after you enter your username and Application Password.

---

## Tips for Good Results

- **Be specific.** *Properties for rent in Miami under 3,000* works better than *cheap homes*.
- **Review changes.** Most assistants ask before they use a tool. Read what they plan to do before you allow it.
- **Check new drafts.** Open **Easy Real Estate ➤ Properties ➤ Drafts**, check the details, add photos and publish.
- **Changes count as your changes.** A change made by an assistant runs your [Event Webhooks](event-webhooks.md), chat alerts and CRM automations, just like a change you make in WordPress.

---

## Troubleshooting

!!! error "**The assistant fails to connect**"
    - Click **Test connection** on the settings page. If it says the username or Application Password is wrong, use your **login name** as the username and a password **generated by WordPress**, then copy the new setup code.
    - Check that **MCP Server** is enabled and saved.
    - Check that the site uses **https**. Application Passwords don't work without it.

!!! error "**ChatGPT or claude.ai can't connect**"
    - The site must use **https** and be reachable from the internet.
    - Check that **Sign In From Web Apps** is enabled and saved.
    - In **Settings ➤ Permalinks**, choose any structure except **Plain**.
    - Security or firewall plugins must not block `/wp-json/` or `/.well-known/` addresses on your site.
    - If you clicked **Cancel** by mistake, start the connection again from the app.

!!! error "**The settings page says WordPress 6.9 or later is needed**"
    Update WordPress to the latest version.

!!! error "**The settings page says the RealHomes REST API is turned off**"
    Turn on **RealHomes REST API** in **Settings ➤ Miscellaneous ➤ Web Hooks**.

!!! error "**The assistant can't add or change anything**"
    Set **Allowed Actions** to **Read and edit**. Also check that your user's role can add and edit properties.

!!! error "**The assistant doesn't see any CRM tools**"
    The CRM tools need the **RealHomes CRM** plugin, and the connected user must be an administrator.

!!! error "**The assistant can't find a property I can see on the site**"
    The assistant only sees what your account can see. Agents and owners can read drafts of their own properties only.

!!! tip "For developers"
    Every tool is a WordPress ability in the `realhomes` and `realhomes-crm` categories, so the official [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter) can serve them too. The built-in server lives at `/wp-json/ere/v1/mcp`. Web apps sign in with OAuth 2.1 (authorization code with PKCE, dynamic client registration and refresh tokens); the discovery documents are at `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`. Filters: `ere_mcp_enabled`, `ere_mcp_allows_changes`, `ere_mcp_tools`, `ere_mcp_instructions`, `ere_mcp_oauth_enabled` and `ere_mcp_oauth_user_can_connect`.
