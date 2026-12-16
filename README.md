# Beam by Beacons

Connect Antigravity to your [Beacons](https://beacons.ai) account with the official **Beam by Beacons** MCP server and workflow skills. Creators and talent managers can read live analytics, manage Link in Bio and Media Kit pages, run their Store, track Brand Deals, draft Invoices, and operate Beacons for Managers rosters and campaign reports right from chat.

## Getting Started

1. **Install the plugin** from the Antigravity Marketplace, or via the Antigravity CLI:
   ```bash
   agy plugin install beam-by-beacons@antigravity-plugins-partners
   # Or directly from GitHub:
   agy plugin install https://github.com/Beacons-AI/beam-by-beacons-mcp
   ```
2. **Sign in with Beacons**: The first time you invoke a Beacons tool, Antigravity opens your browser to sign in and authorize access on `account.beacons.ai/authorize` via OAuth 2.1 (PKCE). No manual API keys are required.
3. **Revoke anytime**: Disconnect from **Beacons Account Settings → Integrations / API & MCP**.

## What's Included

### Hosted MCP Server (`api`)
Connects over Streamable HTTP to `https://beacons.ai/api/v001/creator/mcp` with OAuth 2.1 authentication.

**For Creators (included on every Beacons plan):**
- **Account & Analytics**: Profile overview, connected socials/payouts/domains, Link in Bio, Media Kit, Store, Smart Reply, and Email Marketing analytics.
- **Link in Bio & Media Kit**: Read and update pages, blocks, links, appearance, site settings, short links, QR codes, rate cards, brand partners, and case studies.
- **Store & Commerce**: Inspect and update Shop products, store settings, percentage discount codes, orders, order confirmations, and payout history.
- **Brand Deals, Pricing & Invoicing**: Search brand deals, look up brand info and rate benchmarks, inspect invoices, and create draft invoices.
- **Engagement & Email Marketing**: View posts, comments, Smart Reply automations, email broadcasts, automations, groups, and templates.
- **Meeting Notes & Reminders**: Review meeting briefs, transcripts, call notes, and reminders.

**For Talent Agencies (paid Beacons for Managers plans):**
- **Roster CRM**: List/search creators, invite, add, or remove talent, and manage CRM profiles, custom fields, social handles, and manual social stats.
- **Pitching & Agency Media Kits**: Create and update branded pitch rosters, decks, agency Media Kits, and organization Brand Kits.
- **Campaign Reporting**: Track roster posts, brand mentions, organization analytics, and live brand campaign reports.

### Bundled Skills
- `/creator-ops` — Safe read-before-write workflows for managing a creator's Beacons account.
- `/agency-ops` — End-to-end workflows for Beacons for Managers rosters, pitching, and campaign reporting.

## Safety & Permissions

- **Account-scoped authorization**: Every call is scoped to your authenticated Beacons account and (for agency tools) your live Beacons for Managers subscription and portal role.
- **Two-phase confirmation**: High-impact mutations require explicit confirmation before executing.
- **Draft-only invoicing**: Creating an invoice saves a draft in Beacons and never emails the payer automatically.

## Example Prompts

- *"Show my Beacons account overview, connected socials, and recent analytics."*
- *"Review my Beacons Link in Bio blocks and Media Kit and suggest improvements."*
- *"Summarize my active Beacons brand deals, store orders, and recent payouts."*
- *"List my Beacons for Managers organizations and pull a campaign performance summary for our latest report."*

## Links & Support

- **Website**: [beacons.ai/beam](https://beacons.ai/beam)
- **Privacy Policy**: [beacons.ai/i/beacons-privacy-policy](https://beacons.ai/i/beacons-privacy-policy)
- **Terms of Service**: [beacons.ai/i/terms-and-conditions](https://beacons.ai/i/terms-and-conditions)
- **Support**: [support@beacons.ai](mailto:support@beacons.ai)
