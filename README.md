# The Opening Line

A trust-first tool for crafting personalised LinkedIn connection questions. Paste a profile and recent posts, get 3–4 questions grounded in what the person actually cares about — designed to open a conversation, not close a deal.

## How it works

1. You paste in the About section, role, and a few recent posts from a prospect's LinkedIn profile.
2. A Netlify serverless function sends that context to Claude (Anthropic's API) with a carefully tuned prompt that explicitly rejects sales-driven framing.
3. You get 3–4 questions back, each with a short rationale explaining what signal it draws on.

Nothing is stored. The API key lives server-side only.

## Project structure

```
trust-questions/
├── public/
│   └── index.html            # Single-page frontend (no build step)
├── netlify/
│   └── functions/
│       └── generate.js       # Serverless function that calls Claude API
├── netlify.toml              # Netlify config
├── package.json
└── README.md
```

## Deploy to Netlify

### Option A: Drag-and-drop (fastest)

1. Zip this entire folder.
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Deploy manually** → drag the folder in.
3. Once deployed, go to **Site settings → Environment variables** and add:
   - Key: `ANTHROPIC_API_KEY`
   - Value: your key from [console.anthropic.com](https://console.anthropic.com)
4. Trigger a redeploy so the function picks up the env var.

### Option B: Git-based (recommended for ongoing changes)

1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import from Git** → pick the repo.
3. Build settings are auto-detected from `netlify.toml`. Leave defaults.
4. Under **Site settings → Environment variables**, add `ANTHROPIC_API_KEY`.
5. Deploy.

### Option C: Netlify CLI (for local testing)

```bash
npm install -g netlify-cli
cd trust-questions
netlify dev
```

Set your API key locally by creating a `.env` file in the project root:

```
ANTHROPIC_API_KEY=sk-ant-...
```

Then open http://localhost:8888.

## Getting an API key

1. Sign up at [console.anthropic.com](https://console.anthropic.com).
2. Add a payment method (there's a small free credit to start).
3. Create an API key and paste it into Netlify's environment variables.

Cost per question generation is roughly $0.01–0.03 depending on input length.

## Customising the prompt

The prompt that shapes the questions lives in `netlify/functions/generate.js` under `systemPrompt`. Edit that to change the tone, style, or constraints. For example:

- Want shorter, punchier questions? Add "Keep each question under 25 words."
- Want a specific industry lens? Add "The user operates in the climate tech space — use that framing."
- Want to skip the rationale? Remove the `rationale` field from the JSON schema in the prompt and in `index.html`'s render function.

## Why paste-based input, not scraping?

LinkedIn aggressively blocks scrapers and their Terms of Service prohibit it. Paste-based input is ToS-safe, reliable, fast in practice (~30 seconds per prospect), and avoids account-ban risk. If you later want automation, [Proxycurl](https://nubela.co/proxycurl/) is a legit paid API option; you'd swap the frontend textarea for a LinkedIn URL input and have the Netlify function call Proxycurl before Claude.
