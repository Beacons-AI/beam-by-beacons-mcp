---
name: agency-ops
description: >-
  Manage a Beacons for Managers (BFM) talent agency workspace via the Beam by
  Beacons MCP server — rosters, creator CRM profiles, agency Media Kits, pitch
  decks, brand mentions, and campaign reports. Use when a manager asks about
  their agency, roster creators, pitching, or campaign reporting. Don't use for
  individual creator accounts (use creator-ops) or non-Beacons agencies and CRM
  tools.
---

# Beacons for Managers (Agency) Operations

Use the bundled `api` MCP server (Beam by Beacons) to manage a talent agency's roster, pitching materials, and campaign reports. Agency tools require an active paid **Beacons for Managers** subscription and respect the signed-in user's portal role (`Owner`, `Admin`, or `Member`).

## Required First Step

Always call `list_organizations` first to retrieve the user's `organization_uid`. Every organization-scoped tool requires a valid `organization_uid` returned by `list_organizations`. If no paid Beacons for Managers organization is returned, let the user know that agency tools are only available on paid Beacons for Managers plans.

## Core Workflows

- **Organization profile & Brand Kit**: Read with `get_organization_info`; update organization name, contact info, public visibility, logo/badge, and shared Brand Kit colors/fonts with `set_organization_info` (confirm first, since Brand Kit edits restyle existing rosters, decks, and agency Media Kits).
- **Roster CRM & onboarding**: List or search roster talent with `list_organization_creators`, `search_organization_creators`, and `list_organization_creator_custom_fields`. Add, invite, or remove creators with `send_organization_creator_invite`, `create_organization_creator`, `create_organization_creators`, and `delete_organization_creators`; attach social handles or update roster status, notes, CRM profile fields, custom fields, or manual social stats with `add_organization_creator_social_account`, `update_organization_creator`, and `set_organization_creator_custom_field`.
- **Pitch materials & agency Media Kits**: Read with `list_organization_pitch_materials` and `list_organization_media_kits` (pass a specific item ID to fetch it in full). Create or edit pitch rosters/decks with `set_organization_pitch_material`, and agency-branded Media Kits with `set_organization_media_kit`.
- **Content, brand mentions & campaign reports**: Inspect agency-wide performance and creator posts with `get_organization_analytics`, `list_organization_creator_posts`, `search_organization_content`, and `list_organization_brand_mentions`. Inspect, create, or update live brand campaign reports with `list_organization_reports` and `set_organization_report`.

## Guardrails

1. Confirm before inviting or removing creators (`send_organization_creator_invite`, `delete_organization_creators`), attaching social accounts or overwriting custom fields (`add_organization_creator_social_account`, `set_organization_creator_custom_field`), modifying live pitch materials or agency Media Kits (`set_organization_pitch_material`, `set_organization_media_kit`), creating or updating live brand campaign reports (`set_organization_report`), or updating organization-wide Brand Kit styling (`set_organization_info`). Summarize the exact target, parameters, and impact and wait for explicit user confirmation.
2. Agency tools never edit a creator's personal Link in Bio or personal Media Kit — only agency-owned records.
3. If an action returns `status: "needs_confirmation"`, show the impact summary to the user and only re-submit with the `confirmation_token` after explicit approval.
