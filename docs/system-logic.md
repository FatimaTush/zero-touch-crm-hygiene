# System logic

This is the working detail behind the build: the fields, the formulas, the Make scenario and the known limits. Everything here was read from the live Airtable base and the exported Make scenario. The data is sample trade show data, not a client's.

## Flow

Capture, validate, sync, confirm, monitor.

1. A lead enters Airtable through a form or direct entry (Table 1).
2. A formula field, Data Clean Status, checks whether the lead is complete.
3. A Make scenario runs every 15 minutes and picks up only records marked clean.
4. Make creates or updates the matching HubSpot contact.
5. Make writes the HubSpot contact ID back to the Airtable record and ticks Synced to CRM.
6. A second formula field, Reconciliation Status, flags records that are stuck or stale.

The 15-minute schedule is a scenario setting in Make and is not stored in the exported blueprint.

## Airtable fields

| Field | Type | Purpose |
| --- | --- | --- |
| Name | Text | Required for validation |
| Email | Text | Required for validation, used as the HubSpot match key |
| Company Name | Text | Mapped to HubSpot |
| Event Name | Text | Required for validation |
| Event Start Date | Date | Mapped to HubSpot |
| Booth Specs | Single select | Mapped to HubSpot |
| Business Model Category | Single select | Mapped to HubSpot |
| Data Clean Status | Formula | Validation gate |
| Last Modifed | Last modified time, all editable fields | Make trigger field, also drives the monitoring clock |
| Synced to CRM | Checkbox | Set by Make after a successful sync |
| HubSpot ID | Text | HubSpot contact ID, written back by Make |
| Hours Since Update | Formula | Hours since the last edit |
| Reconciliation Status | Formula | Flags stuck and stale records |

"Last Modifed" is spelled that way in the live base. The Make trigger references the field by that name, so it was left unchanged.

## Formulas

Data Clean Status:

    IF(
      AND(
        {Name} != "",
        {Email} != "",
        {Event Name} != ""
      ),
      "✅ CLEAN",
      "❌ MISSING REQUIRED DATA"
    )

Hours Since Update:

    DATETIME_DIFF(NOW(), {Last Modifed}, 'hours')

Reconciliation Status:

    IF(
      AND({Name} = "", {Email} = "", {Event Name} = ""),
      "",
      IF(
        AND({Data Clean Status} = "✅ CLEAN", {Synced to CRM} != TRUE(), {Hours Since Update} > 1),
        "⚠️ STUCK - clean but not synced",
        IF(
          AND({Data Clean Status} = "❌ MISSING REQUIRED DATA", {Hours Since Update} > 24),
          "⚠️ STALE - needs follow-up",
          "OK"
        )
      )
    )

How the statuses read:

- STUCK: the record passed validation, is not marked synced, and has not been touched for more than 1 hour. Something failed between Airtable and HubSpot.
- STALE: the record is incomplete and has sat untouched for more than 24 hours. A person needs to fix it.
- A completely empty row returns blank. Anything else returns OK.

## Make scenario

The scenario is named Integration Airtable. A sanitized copy is in `exports/make-blueprint.json`. Base, table, view and connection IDs are replaced with placeholders, so the file is a reference copy and will not import into Make without reselecting them.

| Step | Module | Settings |
| --- | --- | --- |
| 1 | Airtable, Watch Records | Trigger field: Last Modifed. Filter formula: `{Data Clean Status} = '✅ CLEAN'`. Limit: 10 records per run |
| 2 | HubSpot CRM, Create or Update a Contact | Matches on email, so an existing contact is updated rather than duplicated |
| 3 | Airtable, Update a Record | Sets Synced to CRM to true and HubSpot ID to the contact ID from step 2 |

Error handling on the HubSpot step: a Break handler retries 3 times, 15 minutes apart. Failed executions are stored in Make's Incomplete Executions. The scenario setting for consecutive errors is 3.

Field mapping into HubSpot:

| Airtable field | HubSpot property |
| --- | --- |
| Email | email |
| Name | firstname |
| Company Name | company |
| Booth Specs | booth_specs |
| Business Model Category | business_model_category |
| Event Name | event_name |
| Event Start Date | event_start_date |

The four custom properties (booth_specs, business_model_category, event_name, event_start_date) were created in HubSpot to match the Airtable schema.

## Known limits

- Validation checks that required fields are filled in, not that they are correct. An invalid email format passes.
- The full Name field maps into HubSpot's first name property. Nothing maps to last name.
- Contacts match on exact email only. Near-duplicates with a different spelling or a second address are not caught.
- Reconciliation Status returns OK for an incomplete record younger than 24 hours. PENDING would describe it more accurately.
- The trigger filter checks for CLEAN but not for Synced to CRM, so a synced record that is edited again is sent to HubSpot again. The email match updates the existing contact and does not create a duplicate. In the recorded run history, idle runs used one operation each and transferred no data, so the write-back itself did not cause reprocessing.
- Monitoring is pull-based. Someone has to open the Reconciliation Queue to see the flags.
- There is one intake source.

## What version 2 would change

- Add a Synced to CRM check to the trigger filter.
- Validate email format and dates, not just presence.
- Push STUCK and STALE flags to Slack or email.
- Map first and last name separately.
- Add a PENDING status for recent incomplete records.
- Extend the same staging, validation and sync pattern to a second intake source.
