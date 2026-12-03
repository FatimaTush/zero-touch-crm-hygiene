# Zero-Touch CRM Hygiene

A staging, validation and sync layer between Airtable and HubSpot, built in Make. Leads are checked in Airtable before they reach the CRM, clean records sync every 15 minutes, and records that stall or go stale are flagged.

This is a demo build on sample trade show data, with a HubSpot sandbox as the CRM. It is not a client engagement.

## The problem

Trade show leads are captured fast, by people on their feet, and fields get skipped. If those leads flow straight into the CRM, it fills with incomplete contacts and nobody can tell which leads never arrived.

## The design decision

The CRM never receives raw intake. Every lead lands in an Airtable staging table first, and only records that pass a validation formula are allowed through.

Intake form → Airtable staging table → validation formula → Make (every 15 minutes) → HubSpot → contact ID written back to Airtable → reconciliation flags

## What zero-touch means here

On the clean path nobody enters, exports or copies anything. A complete lead reaches HubSpot and its contact ID comes back to Airtable without a person touching it. Exceptions are flagged instead of sitting unnoticed, but a person still has to fix them.

## How it works

1. **Intake.** An Airtable form with seven required fields. Direct entry into the table is also possible, which is why validation exists as a second gate.
2. **Validation.** A formula field, Data Clean Status, checks that name, email and event name are filled in. Records that fail are held back.
3. **Sync.** Make runs every 15 minutes, picks up only clean records and creates or updates the matching HubSpot contact, matching on email.
4. **Confirmation.** Make writes the HubSpot contact ID back to the Airtable record and ticks Synced to CRM.
5. **Monitoring.** A second formula field, Reconciliation Status, flags a clean record that has not synced after an hour as STUCK, and an incomplete record untouched for 24 hours as STALE.
6. **Failure handling.** If the HubSpot step errors, Make retries 3 times, 15 minutes apart, and stores the failed run for review.

## What the test run shows

August 2026, sample data.

![Airtable staging table](assets/02-airtable-staging-table.png)

Eight leads in staging. Six passed validation and synced, each with a HubSpot ID. Two were held back for missing required data. Delta Fixtures, missing a name, was flagged STALE after 39 hours without anyone checking.

![Make run history](assets/04-make-run-history.png)

Eight consecutive scheduled runs, 15 minutes apart, all successful, at one operation each.

![Make scenario](assets/03-make-scenario.png)

The scenario with its three modules and the retry handler. A run on August 7 used 11 operations, against 1 operation for each of the later runs above.

![HubSpot contacts](assets/05-hubspot-contacts.png)

Synced leads in the HubSpot sandbox with booth specs, business model category, event name and event start date filled in. This screenshot was captured at a different time from the staging table and includes one more contact.

![Intake form](assets/01-intake-form.png)

The intake form. All seven fields are required.

## What this does not show

- Retry is configured, but there is no recorded failed run, so it is untested here.
- STUCK is defined in the formula, but no screenshot captures a record in that state.
- One intake source, one test dataset and a sandbox CRM.

## Known limits

- Validation checks that fields are filled in, not that they are correct.
- The full name maps into HubSpot's first name property.
- Contacts match on exact email only.
- Marcus Web, missing an email, reads OK at 20 hours because the stale rule starts at 24.
- The trigger filter does not exclude records that are already synced.

The full list and the version 2 changes are in `docs/system-logic.md`.

## Repository contents

- `docs/system-logic.md`: fields, formulas, scenario settings, HubSpot mapping and limits
- `exports/make-blueprint.json`: sanitized copy of the Make scenario. It is a reference copy and will not import without reselecting the connections
- `assets/`: screenshots from the test run, with email addresses and contact owner details covered

## Where this pattern applies

Any intake where people enter data under time pressure and the data feeds a CRM: event leads, web forms, imported lists. The staging, validation and sync pattern carries over. Only the required fields and the mapping change.

## Tools

Airtable, Make, HubSpot (sandbox)
