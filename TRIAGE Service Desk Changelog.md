# TRIAGE Service Desk Changelog

Changelog, 21 November 2026. Covers everything changed after the P1 routes and /purge build.

## Added

- **Two-way replies on tickets**
  - `/reply ticket message` lets staff message the requester.
  - Every bot DM to a requester now has a **Reply** button, which opens a form and forwards the answer to staff.
  - P1 escalation DMs also carry a Reply button, so the routed person can answer from the DM.
  - Requester replies go to whoever last replied as staff, then the P1 route's person, then the owner.
  - Replies on closed tickets bounce with "open a new ticket," and the first staff reply moves a NEW ticket to TRIAGED.
  - Requesters only ever see "Service Desk." Staff names show up only in the log.
- **`/thread ticket`** shows a ticket's details and full conversation with timestamps.
- **`/allowlist`** shows who's on the allowlist and which routes each person holds.
- **Route autocomplete** on `/allow`, `/unallow`, and `/removeroute`, so Discord suggests your route labels as you type.
- **Per-user route access**
  - `/allow user route` grants a route, and you can run it again to grant more.
  - `/unallow user route` revokes one route, and `/unallow user` removes the person and all their routes.

## Changed

- **Staff access now uses a role, not Administrator.** Anyone with the role in `DISCORD_STAFF_ROLE_ID` can use staff commands. If the variable isn't set, it falls back to requiring Administrator. The bot owner always passes.
  - Commands no longer hide behind Discord's permission system, so everyone sees them and non-staff get "Insufficient authorization."
  - `/status` is public, and `/purge` is owner-only.
- **The Urgent (P1) option only appears for allowlisted users.**
  - The route menu shows only the routes that user holds.
  - With one route, it skips the menu and goes straight to the form. With none, the escalation goes to the owner.
  - Access is re-checked on every click and form submit, so old menus can't be abused.
- **Allowlisted users skip the 60-second cooldown.**
- **Auto-close now measures from the last message**, not ticket creation, so an active conversation doesn't close after 24 hours.
- **`/purge` also deletes conversation logs**, and message numbering resets.
- **`/removeroute` strips that route from everyone who held it.**

## Removed

- **The instant-forward fast lane.** It briefly got route links, then was dropped in favor of the menu plus P1 tab, so allowlisted users now use the same menu as everyone else.

## Database

- New `messages` table for ticket conversations.
- New `route_access` table, which replaces the old one-route-per-friend `allowlist_routes` table. Existing links are copied across automatically on first startup.

## Config

- New optional environment variable: `DISCORD_STAFF_ROLE_ID`.

## Files touched

- `Program.cs` and `Database.cs` changed in both rounds.
- `Ticket.cs` changed once, to add the `TicketMessage` class.

## Unchanged

- P1 tickets never auto-close. That exemption was already in place before this round of changes.
