---
name: agency-ops
description: >-
  Manage a Beacons for Managers (BFM) talent agency workspace via the Beam by
  Beacons MCP server — rosters, creator CRM profiles, agency Media Kits, pitch
  decks, brand mentions, and campaign reports. Use when a manager asks about
  their agency, roster creators, pitching, or campaign reporting.
---

# Beacons for Managers (Agency) Operations

Use the bundled `beacons` MCP server to manage a talent agency's roster, pitching materials, and campaign reports. Agency tools require an active paid **Beacons for Managers** subscription and respect the signed-in user's portal role (`Owner`, `Admin`, or `Member`).

## Required First Step

Always call `list_organizations` first to retrieve the user's `organization_uid`. Every organization-scoped tool requires a valid `organization_uid` returned by `list_organizations`. If no paid Beacons for Managers organization is returned, let the user know that agency tools are only available on paid Beacons for Managers plans.

## Core Workflows

- **Organization profile & Brand Kit**: Read with `get_organization_info`; update organization name, contact info, public visibility, logo/badge, and shared Brand Kit colors/fonts with `set_organization_info` (confirm first, since Brand Kit edits restyle existing rosters, decks, and agency Media Kits).
- **Roster CRM & onboarding**: List or search roster talent with `list_organization_creators`, `search_organization_creators`, and `list_organization_creator_custom_fields`. Add or invite creators with `send_organization_creator_invite` or `create_organization_creator`; update roster status, notes, CRM profile fields, custom fields, or manual social stats with `update_organization_creator`, `create_organization_creator_custom_field`, `set_organization_creator_custom_field_values`, and `set_organization_creator_manual_stats`.
- **Pitch materials & agency Media Kits**: Read with `list_organization_pitch_materials` and `list_organization_media_kits` (pass a specific item ID to fetch it in full). Create or edit pitch rosters/decks with `create_organization_pitch_material` and `update_organization_pitch_material`, and agency-branded Media Kits with `create_organization_media_kit` and `update_organization_media_kit`.
- **Content, brand mentions & campaign reports**: Inspect agency-wide performance and creator posts with `get_organization_analytics`, `list_organization_creator_posts`, `search_organization_content`, and `list_organization_brand_mentions`. Build or update brand campaign reports with `list_organization_reports`, `create_organization_report`, and `update_organization_report`.

## Guardrails

1. Confirm before inviting creators, modifying live pitch materials/agency Media Kits, or updating organization-wide Brand Kit styling.
2. Agency tools never edit a creator's personal Link in Bio or personal Media Kit — only agency-owned records.
3. If an action returns `status: "needs_confirmation"`, show the impact summary to the user and only re-submit with the `confirmation_token` after explicit approval.
