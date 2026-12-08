---
name: design-md
description: Design systems (colors, fonts, spacing, components, layout rules) of 134 well-known websites, as DESIGN.md files from VoltAgent/awesome-design-md. Use when the user asks for a page, app or component that looks like, is inspired by, or uses the style of a known site or brand (e.g. "come Airbnb", "in stile Linear", "like Stripe"), when they ask which known design to pick, or when a project needs a DESIGN.md to follow.
---

# DESIGN.md library

`sites/<name>.md` holds one DESIGN.md per site: YAML tokens (colors, typography, radii, spacing) followed by prose on layout, components and do/don't rules.

## How to use

1. **Pick the site.** Match the user's request to a file in `sites/` (list below). If nothing matches, say so and suggest the closest 2-3 by feel; read only their `description` lines to compare.
2. **Read only the file you need.** Each is 20-40 KB; never load the whole folder.
3. **Make it the project's design source.** If the project has no `DESIGN.md` at its root, copy the chosen file there (ask first if one exists). Keep its `analyzedBy` and `license` lines.
4. **Build from the tokens.** Turn the YAML into CSS variables or the stack's theme, then follow the prose rules for components and layout.
5. **Inspired by, not a copy.** Use the visual language, not the brand: no real logos, brand names or product copy of that company, and never present the page as that company's. Proprietary fonts (e.g. Airbnb Cereal, SF Pro) need the fallback stack listed in the file or a close free Google Font.

Combine with other design skills: `taste-skill` and `impeccable` for quality rules and audits, `playwright-cli` to check the result in a browser.

## Sites

1win airbnb airtable algolia aljazeera anthropic apple arc basecamp binance bitbucket bmw-m bmw bugatti cal character chase circleci claude clay clickhouse cohere coinbase composio cursor databricks deepseek dell-1996 deloitte dji docker dribbble elevenlabs expo ferrari figma framer gamma gemini ghost gitbook github gitlab hashicorp hp huggingface ibm intercom jenkins jobright kraken lamborghini langchain linear.app loom lovable mastercard mckinsey mercury meta midjourney minimax mintlify miro mistral.ai mixpanel monday mongodb mydealz nerdwallet netlify nike nintendo-2001 notion nuxt nvidia ollama openai opencode.ai oracle oura palantir paypal perplexity pinterest planetscale playstation posthog prisma ramp raycast renault replicate replit resend retool revolut runwayml sanity sap sentry shopify sketch slack snowflake spacex spotify squareup starbucks storybook stripe suno supabase superhuman svelte tailwindcss tesla theverge threads todoist together.ai uber v0 vercel vite vodafone voltagent warp webflow wired wise x.ai ysl zapier 

Source: https://github.com/VoltAgent/awesome-design-md (MIT; individual files may carry a getdesign.md license line, kept as is).
