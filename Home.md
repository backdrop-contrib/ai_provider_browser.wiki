## AI Provider Browser

Run AI prompts, translation, and summarization in the visitor’s browser. Useful for interactive features when the browser and device provide the required built-in AI APIs.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). In the Browser settings, enable the provider and the features you want to offer under **Enabled Browser AI Features**. No provider API key is needed.

## Use and troubleshoot

Grant the corresponding **Use Browser AI Chat/Prompt**, **Use Browser AI Translate**, or **Use Browser AI Summarize** permission to the intended roles on the site's Permissions page. Test a short request signed in as a user with the matching permission, with the site open in a browser that supports the required API.

Backdrop puts the request in the user's session. The browser polls for it, runs the built-in Language Model, Translator, or Summarizer API, and sends the result back to Backdrop. This requires an active browser session and is suited to interactive requests. Keep a site tab open in the foreground if **Only poll in foreground** is enabled.

If an operation is missing, check its feature switch and the user's permission. If the browser reports that the API is unavailable, check browser and device support. First use can require a model or translation language pack download. Adjust **Download Messages** to explain the wait, or review **Timeout (seconds)** and **Polling Interval (seconds)** if requests expire. Streaming chat and tool calling are unavailable. The chat implementation extracts text from messages, even though its model can appear in the vision picker.
