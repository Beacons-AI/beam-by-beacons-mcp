---
name: creator-ops
description: >-
  Manage a creator's Beacons account via the Beam by Beacons MCP server —
  Link in Bio, Media Kit, Shop products and orders, Brand Deals, Pricing,
  Invoices, Smart Replies, Email Marketing, Analytics, and Meeting Notes. Use
  when the user asks to inspect, analyze, or update their Beacons creator
  account. Don't use for Beacons for Managers agency rosters/reports (use
  agency-ops) or non-Beacons link-in-bio, store, or email tools.
---

# Beacons Creator Operations

Use the bundled `api` MCP server (Beam by Beacons) to inspect and manage the signed-in creator's Beacons account. All self-scoped tools automatically derive identity from the OAuth connection and work on every Beacons plan.

## Core Guardrails

1. **Read before replace-style writes.** Before calling `update_media_kit`, `set_email_marketing_settings`, `update_store_product`, `update_link_in_bio_blocks`, `set_link_in_bio_links`, `set_link_in_bio_appearance`, or `set_link_in_bio_settings`, call the matching read tool (`get_media_kit`, `get_email_marketing_settings`, `get_shop_product`, or `get_link_in_bio`) so existing fields are not overwritten unseen.
2. **Confirm before live public edits, outbound emails, campaigns, or deletes.** Before calling any tool that changes live public surfaces (Link in Bio, Media Kit, Shop, Smart Replies), sends customer emails (`send_store_order_confirmation`), creates or modifies email marketing broadcasts/automations/settings (`update_email_marketing_broadcast`, `create_email_marketing_automation`, `update_email_marketing_automation`, `set_email_marketing_settings`), creates or updates store discount codes (`set_discount_code`), deletes records (`set_link_in_bio_page` with `delete: true`, `delete_smart_reply`), or submits a gap report (`create_gap_report`), summarize the exact target, recipients/parameters, and impact and wait for explicit user confirmation.
3. **Handle two-phase confirmations cleanly.** High-impact actions return `status: "needs_confirmation"` with an impact summary and a short-lived `confirmation_token` (10-minute TTL). Present the exact summary to the user, and only re-call with the exact same arguments plus `confirmation_token` after they approve.
4. **Invoices are draft-only.** `create_invoice` creates a draft invoice and never emails the payer; tell the user they can review and send it from Beacons.
5. **Log gaps or blockers once.** If a user asks for a Beacons capability that no tool covers, or hits a blocking tool error, offer to file it with `create_gap_report` and confirm the exact report content before sending.

## Common Workflows

- **Account & health check**: Call `get_account`, `list_connections`, and `get_analytics` to summarize handle, public page URL, plans, connected socials/payouts/domains, and recent performance.
- **Link in Bio**: Read with `get_link_in_bio`; create, edit, or delete pages and blocks with `set_link_in_bio_page`, `create_link_in_bio_block`, `update_link_in_bio_blocks`, `set_link_in_bio_links`, `set_link_in_bio_appearance`, `set_link_in_bio_header_image`, and `set_link_in_bio_settings`. Create shareable assets with `set_short_link`, `generate_qr_code`, and `generate_image`.
- **Media Kit**: Read with `get_media_kit`; update appearance, bio, rate card, brand partners, case studies, or social blocks with `update_media_kit`.
- **Store & commerce**: Inspect catalog, settings, orders, discounts, and payouts with `list_store_products`, `get_shop_product`, `get_store_settings`, `list_store_orders`, `list_discount_codes`, and `list_payouts`. Update products, course lessons, settings, or percentage discount codes with `update_store_product`, `update_course_lesson`, `set_store_settings`, and `set_discount_code`, or resend a completed order receipt with `send_store_order_confirmation`.
- **Brand deals, pricing & invoicing**: Search and inspect deals with `search_brand_deals`, `get_brand_deal`, `get_brand_info`, and `get_pricing_estimate`. Review or draft invoices with `list_invoices` and `create_invoice`.
- **Engagement & Email Marketing**: Inspect posts, comments, and Smart Replies with `list_creator_platform_posts`, `get_post_comments`, `list_smart_replies`, `set_smart_reply`, and `delete_smart_reply`. Inspect or update broadcasts and automations with `list_email_marketing_broadcasts`, `update_email_marketing_broadcast`, `list_email_marketing_automations`, `create_email_marketing_automation`, `update_email_marketing_automation`, `list_email_marketing_groups`, `list_email_marketing_templates`, `get_email_marketing_settings`, and `set_email_marketing_settings`.
- **Meetings & reminders**: Read meeting notes, transcripts, briefs, and reminders with `list_meetings`, `get_meeting`, `list_my_call_notes`, `get_my_call_notes`, and `search_reminders`.
