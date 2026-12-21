# AI Search

!!! info "Important"

    **AI Search** is introduced in RealHomes {== **v5.1.0** ==} (Easy Real Estate **v3.1.0**).

    From RealHomes **v5.2.0** (Easy Real Estate **v3.2.0**) the AI provider, API key and model are set on their own **AI** settings page, shared by every AI feature. Keys you saved before the update are kept.

AI Search lets your visitors describe the home they want **in their own words**, for example:

> *"3 bedroom villa in Miami with a pool under $900,000"*

An AI model reads the sentence and turns it into the normal RealHomes search filters (location, status, type, bedrooms, bathrooms, price, features and keyword). The visitor sees the matching filters as chips with the number of results, a few property previews, and a button to open the full search results page.

---

## How It Works

1. The visitor opens the AI Search box (from the floating button, a menu link or by pressing the `/` key).
2. They type (or speak) what they are looking for.
3. Your website sends the sentence to the AI provider you selected, along with the names of your locations, types, statuses and features.
4. The AI returns the filters, and RealHomes shows the matching properties.

### **What Your Visitors See**

When a visitor opens AI Search, they see a box to type in, a microphone button and a few example searches (made from your own locations and property types):

![AI Search box](images/ai-search/ai-search-dialog.jpg)

After they search, RealHomes shows what the AI understood and the first matching homes:

![AI Search results](images/ai-search/ai-search-results.jpg)

- **Filter chips** – every filter the AI understood, with the number of matching homes. Visitors can remove any chip they don't want.
- **First matches** – a few property previews.
- **Show homes** – opens your normal search results page with these filters.
- **Search it as a keyword** – if some words could not be turned into a filter, visitors can search them as a keyword.
- **Edit request** – change the sentence and search again.

!!! success "Your API key is safe"
    The API key is used only on your server. It is never shown or sent to your visitors.

!!! tip "Works even when the AI is not available"
    If the AI provider does not reply, your daily limit is reached or a visitor searches too often, RealHomes quietly switches to a built-in **quick search**. It reads the sentence on its own and still finds properties, so your visitors never get an empty error.

---

## Enable AI Search

### **Quick Setup**

=== "v5.2.0 and Later"

    1. Go to **Dashboard ➤ RealHomes ➤ Settings** and click **AI** in the menu.
    2. Choose your **AI Provider**.
    3. Paste your **API Key** ([how to get one](#how-to-get-an-api-key)). Leave **Model** empty.
    4. Click **Save Changes**.
    5. Click **AI ➤ AI Search** in the menu and set **AI Search** to **Enable**.
    6. Click **Save Changes**.
    7. Open your website and click the **AI search** button, or press the `/` key, to try it.

=== "v5.1.0"

    1. Go to **Dashboard ➤ RealHomes ➤ Settings**, open the menu and click **Property Settings ➤ Property Search ➤ AI Search**.
    2. Set **AI Search** to **Enable**.
    3. Choose your **AI Provider**.
    4. Paste your **API Key** ([how to get one](#how-to-get-an-api-key)). Leave **Model** empty.
    5. Click **Save Changes**.
    6. Open your website and click the **AI search** button, or press the `/` key, to try it.

The sections below explain every option.

---

## AI Provider Settings

The provider, API key and model are shared by AI Search and the other AI features of RealHomes, such as the [AI Listing Writer](ai-listing-writer.md), so you set them once.

=== "v5.2.0 and Later"

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">AI</span>

=== "v5.1.0"

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Property Settings</span> ➤ <span class="nav-step">Property Search</span> ➤ <span class="nav-step">AI Search</span>

![Choose an AI provider](images/ai-search/ai-settings-provider.png)

### **AI Provider**
Choose the company whose AI model will read your visitors' searches. You need an account and an API key from the provider you select. (Default: OpenAI)

| Provider | Where to get the API key | Default model |
| --- | --- | --- |
| OpenAI | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | `gpt-5.6` |
| Google Gemini | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) | `gemini-3.5-flash-lite` |
| Anthropic Claude | [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys) | `claude-haiku-5-5` |
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | `openai/gpt-oss-20b` |
| Groq | [console.groq.com/keys](https://console.groq.com/keys) | `openai/gpt-oss-20b` |

### **API Key**

![API Key and Model settings](images/ai-search/ai-search-settings-api-key-model.png)

Paste the API key of the selected provider. If you don't have one yet, follow the steps below.

#### How to Get an API Key

An API key is a long secret code that lets your website use the provider's AI. Choose your provider:

=== "OpenAI"

    1. Go to [platform.openai.com](https://platform.openai.com/) and sign up or log in.
    2. Add a payment method and some credit under **Settings ➤ Billing**. OpenAI does not answer requests without credit.
    3. Open the [API keys](https://platform.openai.com/api-keys) page and click **Create new secret key**.
    4. Give it a name, for example *My RealHomes Website*, and click **Create secret key**.
    5. Click **Copy**. The key starts with `sk-`.
    6. Paste it into the **OpenAI API Key** field in RealHomes and click **Save Changes**.

=== "Google Gemini"

    1. Go to [Google AI Studio](https://aistudio.google.com/) and log in with your Google account.
    2. Open the [API keys](https://aistudio.google.com/app/apikey) page and click **Create API key**.
    3. Choose a Google Cloud project (or let Google create one) and confirm.
    4. Copy the key. It starts with `AIza`.
    5. Paste it into the **Google Gemini API Key** field in RealHomes and click **Save Changes**.

    Gemini has a free tier with daily limits. For a busy website, turn on billing in your Google Cloud project.

=== "Anthropic Claude"

    1. Go to [console.anthropic.com](https://console.anthropic.com/) and sign up or log in.
    2. Add credit under **Settings ➤ Billing**.
    3. Open the [API keys](https://console.anthropic.com/settings/keys) page and click **Create Key**.
    4. Give it a name and click **Add**.
    5. Copy the key. It starts with `sk-ant-`.
    6. Paste it into the **Anthropic Claude API Key** field in RealHomes and click **Save Changes**.

=== "OpenRouter"

    OpenRouter gives you one key for models from many companies.

    1. Go to [openrouter.ai](https://openrouter.ai/) and sign up or log in.
    2. Add credit under **Credits**.
    3. Open the [Keys](https://openrouter.ai/keys) page and click **Create Key**.
    4. Give it a name (you can also set a credit limit for this key) and click **Create**.
    5. Copy the key. It starts with `sk-or-`.
    6. Paste it into the **OpenRouter API Key** field in RealHomes and click **Save Changes**.

=== "Groq"

    1. Go to [console.groq.com](https://console.groq.com/) and sign up or log in.
    2. Open the [API Keys](https://console.groq.com/keys) page and click **Create API Key**.
    3. Give it a name and click **Submit**.
    4. Copy the key. It starts with `gsk_`.
    5. Paste it into the **Groq API Key** field in RealHomes and click **Save Changes**.

    Groq has a free tier with rate limits, which is enough for small websites.

!!! warning "Keep your key private"
    Copy the key right away. Most providers show it **only once**. Never share it or paste it in public places. If you think someone else has your key, delete it in your provider account and create a new one.

!!! tip "Keep the key in wp-config.php (optional)"
    If you prefer not to save the key in the database, add it to your **wp-config.php** file instead. Use the line that matches your provider:

    ```php
    define( 'ERE_AI_OPENAI_API_KEY', 'your-key-here' );
    define( 'ERE_AI_GEMINI_API_KEY', 'your-key-here' );
    define( 'ERE_AI_CLAUDE_API_KEY', 'your-key-here' );
    define( 'ERE_AI_OPENROUTER_API_KEY', 'your-key-here' );
    define( 'ERE_AI_GROQ_API_KEY', 'your-key-here' );
    ```

### **Model**
Leave this field empty to use the default model shown in the table above. A small, fast model is enough for search and costs less. Enter a different model name only if you want to use a specific one from your provider.

---

## AI Search Settings

=== "v5.2.0 and Later"

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">AI</span> ➤ <span class="nav-step">AI Search</span>

=== "v5.1.0"

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Property Settings</span> ➤ <span class="nav-step">Property Search</span> ➤ <span class="nav-step">AI Search</span>

![Enable AI Search](images/ai-search/ai-search-settings-enable.png)

### **AI Search**
Turn AI Search on or off. All the other AI Search options appear once it is enabled. (Default: Disable)

---

## Usage Limits

These two options protect your provider bill from heavy use or abuse.

![Usage limits](images/ai-search/ai-search-settings-limits.png)

### **Searches per Visitor per Hour**
How many AI searches one visitor can run in an hour. After that, they get the quick search until the hour is over. Use **0** for no limit. (Default: 20)

### **AI Requests per Day**
The most AI requests your whole website can send in one day. When a search is repeated, the saved answer is used, so it does not count again. Above this limit, visitors get the quick search for the rest of the day. (Default: 1000)

!!! warning "Set a limit with your provider too"
    AI providers charge for every request. We recommend you also set a monthly spending limit in your provider account.

---

## Voice Input & Colour Mode

![Voice Input and Colour Mode settings](images/ai-search/ai-search-settings-voice-colour.png)

### **Voice Input**
Adds a **microphone** button to the AI Search box so visitors can speak instead of typing. (Default: Show)

- It uses the browser's own speech recognition, so it costs you nothing.
- It works in **Chrome, Edge and Safari**. In other browsers the button is hidden.
- It only works on pages served over **HTTPS**, because browsers block the microphone on non-secure pages.

!!! info "Privacy note"
    Some browsers send the recorded audio to their maker's servers (for example, Google or Apple) to turn it into text.

### **Colour Mode**
Choose how the AI Search box looks. Both modes use your theme colours. (Default: Light)

- **Light** – a light box.
- **Dark** – a dark box, best for the Dark demos.
- **Auto** – follows the visitor's device setting (light or dark mode).

---

## Floating AI Search Button

A small **AI search** button stays on the screen corner of every page, so visitors can open AI Search from anywhere.

![Floating AI Search button](images/ai-search/ai-search-floating-button.jpg)

![Floating button settings](images/ai-search/ai-search-settings-floating-button-1.png)

### **Floating AI Search Button**
Show or hide the floating button. (Default: Show)

### **Floating Button Style**
- **Full** – shows the icon and the label.
- **Compact** – shows only the icon, and the label slides out on hover.

(Default: Full)

### **Floating Button Label**
The text on the button. (Default: AI search)

![Floating button position settings](images/ai-search/ai-search-settings-floating-button-2.png)

### **Floating Button Position**
Place the button on the **Left** or **Right** side of the screen. It is mirrored automatically on RTL sites. (Default: Right)

### **Floating Button Vertical Position**
Place the button at the **Top** or **Bottom** of the screen. (Default: Bottom)

### **Floating Button Distance from Top or Bottom (px)**
Increase this value if the button covers something else, such as a sticky header, a chat widget or a cookie bar. (Default: 20)

### **Floating Button on Mobile**
Show or hide the button on mobile phones. (Default: Show)

---

## Open AI Search from Your Own Links

You can also open the AI Search box from your own menu items, buttons or links. You can use any of these ways:

- **Keyboard:** visitors can press the `/` key on any page.
- **Link:** set the link URL to `#rh-ai-search`.
- **CSS class:** add the CSS class `rh_ai_search_trigger` to a menu item or button.

**Example – add an "AI Search" item to your menu:**

1. Go to **Dashboard ➤ Appearance ➤ Menus**.
2. Add a **Custom Link** with the URL `#rh-ai-search` and the link text **AI Search**.
3. Click **Save Menu**.

This is useful if you hide the floating button but still want visitors to find AI Search.

---

## Troubleshooting

!!! error "**The AI Search button does not appear**"
    Make sure **AI Search** is enabled and **Floating AI Search Button** is set to **Show**. If you use a cache plugin, clear the cache after changing these settings.

!!! error "**Searches always show the quick search instead of AI results**"
    Check that the **API Key** on the **AI** settings page is correct and that your provider account has credit. Also check that you have not reached the **AI Requests per Day** limit. If `WP_DEBUG_LOG` is on, the exact reason is written to the `wp-content/debug.log` file.

!!! error "**The microphone button is missing**"
    Voice input needs **HTTPS** and a supported browser (Chrome, Edge or Safari).
