# AI Listing Writer

!!! info "Important"

    The **AI Listing Writer** is introduced in RealHomes {== **v5.2.0** ==} (Easy Real Estate **v3.2.0**).

The **AI Listing Writer** writes your property text for you. It reads the details you have already entered, such as price, bedrooms, bathrooms, area, type, location and features, and writes in one click:

- a **title**
- a **description** with a short list of **key features**
- an **excerpt**
- an **SEO title** and **SEO description** for your SEO plugin

You can also ask it to **improve a description you wrote**, in the tone, length and language you choose. Nothing changes in your property until you click **Use**.

It works in the property editor in WordPress and in the **Submit Property** form of the frontend dashboard, so agents and owners can use it too.

---

## Before You Start

The AI Listing Writer uses the same AI provider and API key as **AI Search**. If you already use AI Search, your key is in place and you only need to [turn the writer on](#ai-listing-writer-settings).

If you don't use AI Search, set a provider and API key first:

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">AI</span>

1. Choose your **AI Provider**: OpenAI, Google Gemini, Anthropic Claude, OpenRouter or Groq.
2. Paste your **API Key**. See [How to Get an API Key](ai-search.md#how-to-get-an-api-key).
3. Click **Save Changes**.

AI Search itself can stay disabled. Each text costs a fraction of a cent, billed by the provider to your own account.

---

## AI Listing Writer Settings

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">AI</span> ➤ <span class="nav-step">AI Listing Writer</span>

![AI Listing Writer settings](images/ai-listing-writer/ai-listing-writer-settings-1.png)

### **AI Listing Writer**
Turn the writer on or off. When it is off, the **Write with AI** box doesn't appear in the property editor or the dashboard. Choose **Enable** and save to start using it. (Default: Disable)

### **Writing Model**
Leave this field empty to use the model set on the **AI** page. That model is chosen for AI Search, where a small, fast model is enough.

Writing a good description is harder than reading a search, so a larger model writes better text and sticks more closely to your property's details. Enter a larger model of the same provider here if you want better results, for example:

| Provider | Example of a larger model |
| --- | --- |
| OpenAI | `gpt-5.6` |
| Google Gemini | `gemini-3.5-flash` |
| Anthropic Claude | `claude-sonnet-5-5` |
| OpenRouter | any model id from [openrouter.ai/models](https://openrouter.ai/models) |

AI Search keeps using its own model.

![Tone, length and daily limit settings](images/ai-listing-writer/ai-listing-writer-settings-2.png)

### **Default Tone**
The tone selected when the **Write with AI** box opens. Users can change it for each text. (Default: Professional)

- **Professional** – clear and confident.
- **Luxury** – elegant, for high-end homes.
- **Friendly** – warm, like a helpful local agent.
- **Short and simple** – plain words and short sentences.

### **Default Length**
The length of the description selected when the box opens. (Default: Medium)

- **Short** – about 70 to 110 words.
- **Medium** – about 150 to 220 words.
- **Long** – about 280 to 380 words.

### **Texts per Day**
The most texts your whole website can write in one day. It protects your provider bill. Use **0** for no limit. (Default: 200)

Each user can also write up to 30 texts an hour.

---

## Write with AI in the Property Editor

1. Go to **Dashboard ➤ Easy Real Estate ➤ Properties** and add or edit a property.
2. Fill in the property details: price, bedrooms, bathrooms, area, type, status, location, features and any additional details. The more you fill in, the better the text.
3. Find the **AI Listing Writer** box below the content.

    ![AI Listing Writer box in the property editor](images/ai-listing-writer/ai-listing-writer-editor-box.png)

4. Choose the options:
    - **Write** – *New text from the details* writes everything from scratch. *Improve my description* rewrites the description you have already written, keeping its facts.
    - **Tone** and **Length** – how the text should sound and how long it should be.
    - **Language** – the language of the text. It starts with your site's language, and you can pick another one, for example to write a Spanish version.
    - **Anything to mention** – optional notes the details don't cover, for example *sea view, renovated kitchen, 5 minutes to the beach*.
5. Click **Write with AI**. After a few seconds the text appears.

    ![Text written by the AI Listing Writer](images/ai-listing-writer/ai-listing-writer-editor-result.png)

6. Read the text, then click **Use** on each part you want. If the property already has a description, **Use** asks before it replaces it.
7. Click **Update** or **Publish** to save the property.

Not happy with the result? Click **Write again**, or change the tone or notes and try once more.

The **SEO title** and **SEO description** are not saved in the property. Click **Copy** and paste them into your SEO plugin, such as Yoast SEO or Rank Math.

![SEO title and SEO description](images/ai-listing-writer/ai-listing-writer-editor-seo.png)

!!! warning "Always read the text before you use it"
    The writer is told to use only your property's details and never to invent facts. AI models can still add a detail that is not true for your property, especially small, fast models. Check every fact before you publish, and set a larger **Writing Model** for better accuracy.

---

## Write with AI in the Frontend Dashboard

Agents, owners and other users can use the writer when they add or edit a property in the frontend dashboard.

1. In the dashboard, go to **My Properties ➤ Add Property**, or edit a property.
2. Fill in the property details.
3. Below the description, click **Write with AI** to open the box.

    ![Write with AI in the dashboard Submit Property form](images/ai-listing-writer/ai-listing-writer-dashboard.png)

4. Choose the options and click **Write with AI**.
5. Click **Use title and description**, or **Use** on each part, to fill in the form.
6. Submit the property as usual.

The dashboard form has no excerpt field, so the writer fills in the title and description only.

### **Who Can Use It**

The writer follows the role options in **Settings ➤ Users Management ➤ Access Management**:

- To write for a **new property**, the user's role needs **Submit Listings**.
- To write for an **existing property**, the user's role needs **Manage Listings**, and the property must be the user's own (administrators can write for any property).

Visitors who are not logged in never see the writer.

---

## Languages

The writer can write in English, Spanish, French, German, Italian, Portuguese, Dutch, Turkish, Russian, Arabic, Hebrew, Hindi, Urdu and Simplified Chinese. With WPML or Polylang, it starts with the language you are working in.

---

## Troubleshooting

!!! error "**I don't see the Write with AI box**"
    - Check that **AI Listing Writer** is enabled in **Settings ➤ AI ➤ AI Listing Writer**.
    - Check that an **AI Provider** and **API Key** are saved in **Settings ➤ AI**. Administrators without a key see a short note with a link to the settings instead of the box.
    - In the dashboard, check that the user's role can submit or manage listings.

!!! error "**It says it could not write the text**"
    Check that the **API Key** on the **AI** settings page is correct and that your provider account has credit. Also check that you have not reached the **Texts per Day** limit. If `WP_DEBUG_LOG` is on, the exact reason is written to the `wp-content/debug.log` file.

!!! error "**It asks for more details**"
    The writer needs at least two details, such as price and bedrooms, or a note in **Anything to mention**. To use **Improve my description**, write a description first.

!!! error "**The text mentions something that is not true**"
    Edit the text before you save it, or click **Write again**. For better accuracy, enter a larger model in **Writing Model**.
