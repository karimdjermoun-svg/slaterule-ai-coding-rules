# SlateRule AI Coding Rules Pack (2026)

Drop-in compliance and security rules for **Cursor** (`.cursorrules`), **Claude Code** (`CLAUDE.md`), **Codex / OpenAI Agents** (`AGENTS.md`), **Windsurf** (`.windsurfrules`), and **GitHub Copilot** (`.github/copilot-instructions.md`).

Instructs your AI coding agent to verify **DMARC/SPF**, **HTTP security headers (CSP, HSTS, X-Frame-Options)**, **EU EAA / WCAG 2.1 AA**, **PCI DSS 4.0.1 (6.4.3 / 11.6.1 SRI)**, **EU CRA SBOMs**, and **redirect/link integrity** via the free, no-auth **SlateRule MCP server** (`https://slaterule.com/mcp`) before shipping.

## Quick Start

1. Copy the rule file for your AI editor into your repo root (or pick a stack-specific file in `stacks/`).
2. Add the no-auth SlateRule MCP server:
   ```json
   {
     "mcpServers": {
       "slaterule": {
         "url": "https://slaterule.com/mcp"
       }
     }
   }
   ```
3. Ask your agent: *"Run a SlateRule pre-launch compliance check on my production domain and fix every failing item."*

## Included Files
- `.cursorrules` — Cursor universal compliance & security guardrails
- `CLAUDE.md` — Claude Code pre-deploy verification & MCP workflow
- `AGENTS.md` — OpenAI Codex / cross-agent compliance instructions
- `.windsurfrules` — Windsurf Cascade guardrails
- `copilot-instructions.md` — Copy to `.github/copilot-instructions.md` for GitHub Copilot
- `stacks/nextjs-stripe.md` — Next.js + Stripe PCI 6.4.3 & CSP headers blueprint (`https://slaterule.com/stacks/stripe-nextjs`)
- `stacks/shopify-plus.md` — Shopify / Shopify Plus EAA + PCI 6.4.3 + DMARC (`https://slaterule.com/stacks/shopify-plus`)
- `stacks/lovable-bolt-v0.md` — Lovable, Bolt, v0 vibe-coding launch checklist (`https://slaterule.com/stacks/lovable`)
- `stacks/wordpress-woocommerce.md` — WordPress & WooCommerce hardening (`https://slaterule.com/stacks/woocommerce`)
- `stacks/cloudflare-workers.md` — Cloudflare Workers edge headers & DNS auth (`https://slaterule.com/stacks/cloudflare`)

## Resources
- **Live Master Scanner & Hub:** https://slaterule.com
- **SlateRule Atlas (222 Compliance Guides + Plain-English Glossary):** https://slaterule.com/atlas | https://slaterule.com/atlas/glossary
- **12 Stack Blueprints:** https://slaterule.com/stacks
- **Head-to-Head Domain Compare:** https://slaterule.com/compare
- **Contact:** ops@slaterule.com
