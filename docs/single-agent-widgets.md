# Single Agent Widgets

!!! info "Important"

    These widgets are introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). They are used in the [Dark Single Agent](dark-demos-setup.md) demo.

These widgets help you build a personal website for **one real estate agent**. There are two groups:

- **Agent home page widgets** – for the agent's home page. You type the content yourself.
- **Agent profile widgets** – for the single agent (or agency) page. They read the details of the agent automatically, so one template works for every agent.

You will find all of them in the Elementor panel under the **RealHomes Ultra** category. Type **"Agent"** in the Elementor search box to see them quickly.

| Widget | Group | What It Shows |
| --- | --- | --- |
| [RH: Agent Hero](#rh-agent-hero) | Home page | Big intro with the agent's photo and floating property photos |
| [RH: Agent About](#rh-agent-about) | Home page | The agent's story with a photo, credentials and signature |
| [RH: Agent Process](#rh-agent-process) | Home page | Step-by-step "how I work" section |
| [RH: Agent Track Record](#rh-agent-track-record) | Home page | Counting numbers and comparison bars |
| [RH: Agent Market Insight](#rh-agent-market-insight) | Home page | Mortgage rates and market charts, with optional live data |
| [RH: Agent Profile Hero](#rh-agent-profile-hero) | Profile | Photo, name, figures and contact buttons |
| [RH: Agent Profile About & Details](#rh-agent-profile-about-details) | Profile | Description and details of the agent |
| [RH: Agent Profile Insights](#rh-agent-profile-insights) | Profile | Charts of the agent's listings |
| [RH: Agent Profile Contact](#rh-agent-profile-contact) | Profile | Contact form with ready-made message topics |

!!! tip "Animations and accessibility"
    All animations in these widgets are skipped in the Elementor editor and for visitors who turned on **reduced motion** in their device settings. Every widget also works on tablets, phones and RTL websites.

---

## Agent Home Page Widgets

### **RH: Agent Hero**

The first screen of the agent's website. The agent's photo starts as an arch. While the visitor scrolls, the floating property photos fly past and the portrait grows to fill half the screen, next to a panel with the agent's introduction.

**Main options:**

- **Intro** – the title (with an accent part in italics) and two buttons.
- **Portrait** – the agent's photo and its focal point. A **tall photo** works best.
- **Floating Photos** – photos of sold or listed homes around the title. For each photo set the position, width, shape and **Depth** (0.1 = far away, 1 = close). You can also choose which photos show on mobile and where.
- **Agent Panel** – the agent's name, an introduction, key figures (for example *$120M sold*) and a button.
- **Market Tape** – a moving strip of market figures, for example mortgage rates with their change.

### **RH: Agent About**

The agent's story next to a photo.

**Main options:**

- **Photo** – the photo, an optional caption and its position. On desktop the photo can stay on screen while the text scrolls.
- **Story** – a title and the story text. Wrap words in `<em></em>` to show them in italics and the accent colour.
- **Credentials** – short value and label pairs, for example *15 years – In Miami real estate*.
- **Signature** – a sign-off text, or a scanned signature image (transparent PNG or SVG).
- **Motion** – the story text can light up word by word while scrolling.

### **RH: Agent Process**

Explains how the agent works, step by step (for example: *Meet → Price → Market → Close*).

**Main options:**

- **Heading** – a kicker and a title.
- **Steps** – a title and text for each step.
- **Progress and Motion** – on desktop, a large step counter (*01 / 04*) and a progress line follow the step being read, and the other steps are dimmed. The heading can stay on screen while the steps scroll.

### **RH: Agent Track Record**

Shows the agent's results with numbers that count up and bars that compare the agent with the market.

**Main options:**

- **Counters** – a prefix, number, suffix and label for each counter, for example **$** **120** **M** *Sold last year*. Decimals and thousands separators are kept (for example 4.98 or 1,250).
- **Comparison** – bars that compare two values, for example *Days on market: agent 18 – area average 42*. Set the **Scale Maximum** or leave it empty.
- **Source Note** – where the figures come from. Links are allowed.

### **RH: Agent Market Insight**

Shows mortgage rates and local market figures in three cards with charts: **Then and Now**, **Up and Down** and figure tiles. Each card also has a table for screen readers.

**Live Data:**

- **Off** – you type every figure yourself.
- **On** – the figures are fetched automatically and kept up to date. Choose the figures you want and the **Area**:
    - **US** for the whole country, or
    - a 5-digit metro (CBSA) code, for example `33100` Miami, `35620` New York, `31080` Los Angeles, `16980` Chicago.

Available live figures: 30-year and 15-year fixed mortgage rates, median listing price, active listings, new listings, pending listings, median days on market and listings with a price cut.

!!! info "Where does live data come from?"
    Live figures come from **FRED** (Federal Reserve Bank of St. Louis), which publishes the Freddie Mac mortgage rates and US housing market data. They are free and need no API key. Live data covers the **United States** only. For other countries, turn **Live Data** off and enter the figures yourself.

---

## Agent Profile Widgets

These widgets read the agent's (or agency's) own details, such as the photo, description, listings, ratings and contact numbers. Use them in an Elementor template for the single agent page.

### **How to Use Them on the Single Agent Page**

1. Go to **Dashboard ➤ Templates ➤ Saved Templates** and click **Add New Template**.
2. Create a **Page** or **Section** template, for example *Single Agent*.
3. Add the profile widgets and click **Publish**. While you edit the template, the widgets show the agent set in **Sample Agent ID For Elementor Editor** in the RealHomes settings (or your first agent), so you can see how it will look.
4. Assign the template:

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Pages</span> ➤ <span class="nav-step">Agents</span> ➤ <span class="nav-step">Agent Single Elementor Template</span>

    For agencies, use **Pages ➤ Agencies ➤ Agency Single Elementor Template**.

5. Open any agent on the front end to see the result.

### **Options in Every Profile Widget**

- **Show:**
    - **Current Agent / Agency** – shows the agent or agency whose page is open. Use this in the single agent template.
    - **Selected Agent / Agency** – always shows the agent you choose. Use this to place an agent's profile on any page, such as the home page of a single agent website.
- **Design Variation** – **Dark** or **Bright**, to match the section the widget sits in.

!!! tip "Works for agencies too"
    The same widgets work on the single agency page. For agencies, the photo shows as a logo and the hero can also show the number of agents.

### **RH: Agent Profile Hero**

The top of the agent page.

**Main options:**

- **Photo** – the agent's featured image (initials are shown when there is none), with an optional offset frame and a **Verified** badge for verified agents.
- **Intro** – a line above the name, details under the name (for example the licence number) and a short introduction from the agent's excerpt.
- **Figures** – number of listings, listings by status, number of agents (agencies only) and rating.
- **Actions** – a **Message** button (link it to the contact form, for example `#contact`), **Phone**, **WhatsApp** and **social links**.

!!! info "Ratings"
    The rating appears once ratings are enabled for agents or agencies and the first rated review is approved.

### **RH: Agent Profile About & Details**

The agent's description and a list of details.

**Main options:**

- **Heading** – the heading and an accented part. `{first_name}` and `{name}` are replaced with the agent's name.
- **Description** – the agent's content, with a **Read more** button after a number of lines (0 shows the whole description).
- **Details** – choose which fields to show, such as phone, email, licence and areas. Empty fields are skipped.

### **RH: Agent Profile Insights**

Bar charts that show where the agent's listings are, for example by city, type or status.

**Main options:**

- **Note** – a short note. `{count}` is the number of published listings.
- **Charts** – add one chart per taxonomy (location, type, status…). **Group Under Top Level** counts neighbourhoods under their city.
- **Bars Per Chart** and **Group The Rest As "Other"** – keep the charts short.
- **No Listings Text** – shown when the agent has no listings. Leave it empty to hide the widget.

### **RH: Agent Profile Contact**

A contact form that sends the message to this agent.

**Main options:**

- **Layout:**
    - **Sidebar** – for a sidebar column. Turn on **Stick While Scrolling** to keep it in view on desktop.
    - **Content Area** – puts the agent's photo, title and call links beside the form on wide screens.
- **Title** and **Reply Time Note** – for example *"Usually replies within an hour"*.
- **Contact Form** – make the phone field required, show field icons.
- **Message Topics** – chips that write a ready message for the visitor, for example *Book a valuation*. `{first_name}`, `{name}` and `{areas}` are replaced.
- **Call Links** – call and WhatsApp links under the form.
- **Agency Card** – a card that links to the agent's agency.

!!! tip "Connect the Message button to the form"
    In the **Advanced** tab of the Agent Profile Contact widget, set the **CSS ID** to `contact`. Then set the **Message** button link in the Agent Profile Hero to `#contact`. Clicking the button scrolls to the form and puts the cursor in the first field.
