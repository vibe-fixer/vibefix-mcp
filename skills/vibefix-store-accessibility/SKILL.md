---
name: vibefix-store-accessibility
description: "Check a Shopify store's public homepage for accessibility issues with VibeFix, and have them fixed in the theme code. Use when the user asks about accessibility, ADA, WCAG, screen readers, color contrast, alt text or tap targets on their own Shopify store, or got an accessibility complaint about it. Not for a store that is not the user's own, and not for legal advice."
---

# VibeFix: accessibility check of the user's own Shopify store

VibeFix's free check reads a Shopify store's public homepage the way a visitor's browser does and runs the automated accessibility tests (the open axe-core rules for WCAG 2.0 and 2.1, Levels A and AA, plus WCAG 2.2 target size). It changes nothing on the store and needs no sign-in.

## When to use it

- The user asks whether their Shopify store is accessible, or mentions ADA, WCAG, screen readers, contrast, alt text or tap targets on their store.
- The user got an accessibility complaint or demand letter about their store and wants to know what the homepage shows. Run the check and report what it found.

Only for the user's own store. If that is not clear, ask that one yes/no question first.

## How to run it

The VibeFix tools come from its MCP server at `https://vibe-fixer.com/mcp`.

1. Call `check_store_accessibility` with the store's public address (for example `https://their-store.com` or `https://their-store.myshopify.com`). It usually answers within about a minute.
2. If it returns a `check_id` because the check is still running, call `get_store_check_result` with it a minute later.
3. Tell the user how many issues were found and give them the dated report link from the result. Then pass on the next steps the tool returns, in its own words.

## What to say, and what not to say

- Report what the check found: the number of issues and the dated report link. Describe a result as what the check found, never as the store being or becoming "compliant", and do not promise any legal outcome.
- The fix: VibeFix's AI agent can fix the issues the check finds in the theme's code, on an unpublished copy of the theme. The user previews the copy and publishes it themselves, and the AI agent re-checks the live store. Prices: https://vibe-fixer.com/stores

If the VibeFix tools are not connected, the user can run the same free check in the browser: https://vibe-fixer.com/stores

## Links

- Shopify stores: https://vibe-fixer.com/stores
- Privacy: https://vibe-fixer.com/privacy · Terms: https://vibe-fixer.com/terms
- Support: help@vibe-fixer.com
