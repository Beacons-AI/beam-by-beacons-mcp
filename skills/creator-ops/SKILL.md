---
name: creator-ops
description: >-
  Manage a creator's Beacons account via the Beam by Beacons MCP server —
  Link in Bio, Media Kit, Shop products and orders, Brand Deals, Pricing,
  Invoices, Smart Replies, Email Marketing, Analytics, and Meeting Notes. Use
  when the user asks to inspect, analyze, or update their Beacons creator
  account.
---

# Beacons Creator Operations

Use the bundled `beacons` MCP server to inspect and manage the signed-in creator's Beacons account. All self-scoped tools automatically derive identity from the OAuth connection and work on every Beacons plan.

## Core Guardrails

1. **Read before replace-style writes.** Before calling `update_media_kit`, `set_email_marketing_settings`, `update_store_product`, `update_link_in_bio_blocks`, `set_link_in_bio_links`, `set_link_in_bio_appearance`, or `set_link_in_bio_settings`, call the matching read tool (`get_media_kit`, `get_email_marketing_settings`, `get_shop_product`, or `get_link_in_bio`) so existing fields are not overwritten unseen.
2. **Confirm before live public edits.** Link in Bio, Media Kit, Shop, and Smart Reply edits change live public surfaces. Summarize the proposed changes and ask the user to confirm before writing.
3. **Handle two-phase confirmations cleanly.** High-impact actions return `status: "needs_confirmation"` with an impact summary and a short-lived `confirmation_token` (10-minute TTL). Present the exact summary to the user, and only re-call with the exact same arguments plus `confirmation_token` after they approve.
4. **Invoices are draft-only.** `create_invoice` creates a draft invoice and never emails the payer; tell the user they can review and send it from Beacons.
5. **Log gaps or blockers once.** If a user asks for a Beacons capability that no tool covers, or hits a blocking tool error, offer to file it with `create_gap_report`.

## Common Workflows

- **Account & health check**: Call `get_account`, `list_connections`, `get_public_page_url`, and `get_analytics` to summarize handle, plans, connected socials/payouts/domains, and recent performance.
- **Link in Bio**: Read with `get_link_in_bio`; edit pages and blocks with `create_link_in_bio_page`, `set_link_in_bio_page`, `delete_link_in_bio_page`, `create_link_in_bio_block`, `update_link_in_bio_blocks`, `set_link_in_bio_links`, `set_link_in_bio_appearance`, and `set_link_in_bio_settings`. Create shareable assets with `generate_short_link`, `update_short_link`, and `generate_qr_code`.
- **Media Kit**: Read with `get_media_kit`; update appearance, bio, rate card, brand partners, case studies, or social blocks with `update_media_kit`.
- **Store & commerce**: Inspect catalog, settings, orders, discounts, and payouts with `list_store_products`, `get_shop_product`, `get_store_settings`, `list_store_orders`, `list_discount_codes`, and `list_payouts`. Update products, settings, or percentage discount codes with `update_store_product`, `set_store_settings`, and `set_discount_code`, or resend a completed order receipt with `send_store_order_confirmation`.
- **Brand deals, pricing & invoicing**: Search and inspect deals with `search_brand_deals`, `get_brand_deal`, `get_brand_info`, `list_top_brand_mention_creators`, and `get_pricing_estimate`. Review or draft invoices with `list_invoices` and `create_invoice`.
- **Engagement & Email Marketing**: Inspect posts, comments, and Smart Replies with `list_creator_platform_posts`, `get_post_comments`, `list_smart_replies`, `set_smart_reply`, and `delete_smart_reply`. Inspect or update broadcasts and automations with `list_email_marketing_broadcasts`, `update_email_marketing_broadcast`, `list_email_marketing_automations`, `create_email_marketing_automation`, `update_email_marketing_automation`, `list_email_marketing_groups`, `list_email_marketing_templates`, `get_email_marketing_settings`, and `set_email_marketing_settings`.
- **Meetings & reminders**: Read meeting notes, transcripts, briefs, and reminders with `list_meetings`, `get_meeting_brief`, `get_meeting_notes`, `get_meeting_transcript`, `list_my_call_notes`, `get_my_call_notes`, and `search_reminders`.
