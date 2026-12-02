# Stale Ticket Nudger

A ServiceNow Flow Designer flow that finds incidents that have gone quiet and nudges the assignee. If a ticket has been stale for 7+ days, it also escalates to the assignee's manager.

Built by Tonieka Lloyd as hands-on practice for the ServiceNow Certified Application Developer (CAD) exam, in a personal developer instance (PDI).

## The business problem

Tickets sit untouched until someone notices. This flow notices for you, every day, and makes sure the right people are told.

## How it works

**Trigger:** Scheduled, Daily at 08:00

| Step | What it does |
|------|--------------|
| 1. Look Up Records | Active incidents not updated since yesterday |
| 2. For Each | Loops over every stale incident |
| 3. Send Email | Emails the assigned user a reminder (subject and body use data pills from the current record) |
| 4. Look Up Records | Active incidents not updated in the last 7 days |
| 5. For Each | Loops over the very stale incidents |
| 6. Send Email | Escalation email to the assignee's manager |

## Concepts practiced

- Flow trigger types (scheduled) and flow vs. subflow vs. action
- Look Up Record vs. **Look Up Records**: only the plural version returns a list that For Each can loop over
- Data pills, including pills from inside a loop (Incident Record)
- Relative date conditions
- Testing with the Test button (bypasses the trigger), Execution Details, and Flow engine log entries
- Debugging a real error ("Email has no recipients") from the flow log
- Capturing work in a local update set

## Test setup

Three test incidents named "Nudger test 1/2/3", assigned to System Administrator. The admin user has a manager set so the escalation has a recipient. Test data is not captured in an update set, so use this background script (global scope) to age the tickets:

```javascript
var gr = new GlideRecord('incident');
gr.addEncodedQuery('short_descriptionSTARTSWITHNudger test');
gr.query();
while (gr.next()) {
  gr.autoSysFields(false);
  gr.setWorkflow(false);
  gr.sys_updated_on = gs.daysAgoStart(5);
  gr.update();
}
```

To test the escalation, age one ticket to 10 days the same way (`gs.daysAgoStart(10)`).

## Results

Test run: nudge loop ran 3 times, escalation loop ran 1 time, all steps Completed. Emails appear in System Mail > Emails. (Outbound email is disabled in a PDI, so messages are generated but not delivered.)

See the `screenshots/` folder.

## Using this in a real instance

The Look Up Records steps include two testing filters: `Assigned to is System Administrator` and `Short description starts with Nudger test`. Remove them for real use. Also add a guard so tickets with no assignee are skipped, since an email with no recipient fails.

## Ideas for next steps

- Real "N days ago" cutoff using a date/time action (needs the IntegrationHub utilities, not installed in my PDI)
- Escalate by assignment group manager
- Post to a team channel instead of email

## Install

Import the update set XML: System Update Sets > Retrieved Update Sets > Import Update Set from XML.
