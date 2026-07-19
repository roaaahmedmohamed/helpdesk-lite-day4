# Repo-Ready Change Brief

## Change Name
Auto Escalation Trigger on SLA Breach

## Jira Work Item
HDL-23 – Auto Escalation on SLA Breach

## Purpose
The purpose of this change is to automatically escalate support tickets when the Service Level Agreement (SLA) response time has been exceeded. This helps ensure overdue tickets receive immediate attention and improves customer support efficiency.

## Expected Behavior
When a ticket exceeds its SLA response time:

- The ticket status changes to **Escalated**
- The escalation timestamp is recorded
- A notification is sent to the assigned support manager
- The escalation event is logged
- The ticket appears in the Escalated queue.

## Files or Modules Likely Affected

- src/services/slaService.js
- src/services/escalationService.js
- src/controllers/ticketController.js
- src/models/Ticket.js
- tests/escalation.test.js

## Evidence

The implementation will be considered successful if:

- All unit tests pass.
- Integration tests confirm automatic escalation.
- The ticket status changes to **Escalated**.
- An escalation log entry is created.
- A notification is successfully sent to the assigned manager.
