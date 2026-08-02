# Twenty CRM Contact + Campaign Sequencer

**Category:** CRM-Integrated Outreach Automation
**Stack:** n8n, Webhook, Twenty CRM API, Code (campaign builder), Split Out, Wait, Gmail

## The Problem

One-off CRM sync isn't enough for sales teams running structured outreach — they need a multi-step email campaign that's aware of CRM contact state, stops automatically when someone replies, and updates engagement status without manual tracking in a spreadsheet.

## The Solution

An end-to-end sequencer that syncs the contact to Twenty CRM, dynamically builds a multi-step campaign, waits between steps, checks for replies before sending the next touch, and updates the CRM's engagement status automatically — fully closing the loop between outreach and CRM data.

## Workflow Steps

- **Receive Leads** — webhook captures incoming leads
- **Normalize Lead / IF Valid Email** — cleans data, rejects invalid entries early
- **Search Twenty CRM** — checks for existing person by email
- **IF Person Exists** — branches:
  - **Exists →** Update Existing Person → Prepare Existing Person
  - **New →** Create New Person → Prepare New Person
- **Build Campaign Steps** — Code node generates the array of outreach steps (subject/body/delay per step)
- **Split Campaign Steps** — breaks the array into individual items
- **Set Email Data** — maps per-step content into email-ready fields
- **Wait Until Step** — timed delay before each send
- **Check for Reply** — polls/searches inbox for a response before continuing
- **IF Reply Found** — branches:
  - **Reply found →** Send Current Email skipped, mark contact **Engaged**
  - **No reply, final step reached →** mark contact **Inactive**
- **Update Final CRM Status** — writes the resulting engagement state back to Twenty CRM

## Why This Design

- Campaign steps are generated dynamically (Code node) rather than hardcoded — the sequence length/content can change without rebuilding the graph
- The reply-check gate before each send is what prevents the classic automation mistake: emailing someone who already responded
- CRM status is the single source of truth at the end — sales reps can filter by Engaged/Inactive directly in the CRM instead of tracking in a spreadsheet

## Potential Extensions

- Add a "Do Not Contact" branch fed by CRM unsubscribe status, checked before every send
- Add per-step A/B variants and log which variant triggered a reply
