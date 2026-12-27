# Incident postmortem template

From DevOps Research: https://devopsresearch.com/incident-management/postmortem-template/
Last updated 2026-12-25. Open the page for the newest version, the sources and the free file.

Most postmortem templates have enough headings. What they lack is an example that shows how much to write under each one, and a rule for what happens afterwards. Both are here.

**[Download the template as a Word file](https://devopsresearch.com/downloads/dev/incident-postmortem-template.docx)** with the empty form, the filled example and the meeting agenda. We don't ask for an email address. You can also copy the text version.

## The template to copy

```
# Postmortem: [what failed, in the customer's words]

Date of incident:            Severity:
Owner of this document:      Status: draft / reviewed / closed
Review meeting:              Shared with:

## Summary (three sentences)
What failed, for how long and what ended it.

## Impact
Who was affected and what they could not do.
Number of customers / requests / orders:
Start:            Detected:            End:
Time to detect:            Time to recover:

## Timeline
Time | What happened | How we know (log, graph, chat)

## Causes
Trigger: the change or event that started it
Why it could happen: what let the trigger through
Why it lasted as long as it did:

## What helped
## What slowed us down
## Where we were lucky

## Follow-up tasks (five at most)
Task | Owner | Due date | How we check that it worked | Ticket
```

"Why it lasted as long as it did" is the field most templates leave out. An outage often has a small cause and a long duration, and the duration is usually easier to fix.

## The same template filled in

This is the invented payment outage from our [incident management process guide](https://devopsresearch.com/incident-management/process/#a-sample-incident).

| Field | Text |
|---|---|
| Title | Some card payments failed for 21 minutes |
| Severity and owner | SEV‑2, payments team |
| Summary | From 14:00 to 14:21 about one card payment in four failed. A new version of the payment service rejected one card type. Rolling it back ended the outage |
| Impact | 310 failed payments from 280 customers. 190 of them paid later the same day |
| Times | Start 14:00, detected 14:02, end 14:21. Detection 2 minutes, recovery 21 minutes |
| Trigger | Version 4.12 of the payment service went live at 13:58 |
| Why it could happen | The test suite had no payment with this card type. The release went to all servers at once |
| Why it lasted | The first engineer could not roll back, because only the payments team had the right to do so. That cost 9 minutes |
| What helped | The error alert came within two minutes. The release log showed the change right away |
| What slowed us down | The payments team had to be called through its schedule before anyone could act |
| Where we were lucky | It happened on a weekday afternoon. At night the second call would have taken longer |

| Follow-up task | Owner | Due | How we check |
|---|---|---|---|
| Add a test payment for each accepted card type | Payments, Ana | 5 working days | A build with the old fault fails |
| Let every on-call engineer roll back any service | Platform, Joel | 10 working days | Someone from another team rolls back in a drill |
| Send new versions to 5% of traffic for 10 minutes first | Platform, Mina | 30 days | The next three releases show the step in the log |

The second task is the most valuable. The missing test caused this outage. The missing right to roll back would have made every outage at this company 9 minutes longer.

## A 45-minute agenda for the review

Send the draft a day before. The meeting is there to correct it and to choose tasks, and not to read it aloud.

1. **Rules and summary, 5 minutes.** Say that nobody is on trial. Read the three sentences and ask if anyone saw something else.
2. **Timeline, 10 minutes.** Look for gaps longer than five minutes. Ask what people knew at that moment and not what they know today.
3. **Causes and duration, 10 minutes.** Ask "what let this happen?" and "what would have ended it ten minutes earlier?"
4. **Tasks, 15 minutes.** Collect ideas, then keep five at most. Drop everything that nobody would do before the end of next month.
5. **Owners, dates and readers, 5 minutes.** One name per task. Decide who gets the report, support and sales included.

Invite the people who responded, one person from support and the owner of the service. Beyond eight people the talk gets careful.

## How to write about mistakes without blame

Blameless does not mean vague. It means that the text explains why an action made sense to a careful person at that moment. Google's book on running services puts the assumption behind it in one sentence:

> "A blamelessly written postmortem assumes that everyone involved in an incident had good intentions."
>
> [Google, Site Reliability Engineering](https://sre.google/sre-book/postmortem-culture/)

Four sentences and what to write in their place:

| Instead of | Write |
|---|---|
| Sam deployed a broken version | Version 4.12 passed all tests and was deployed at 13:58 |
| The engineer should have noticed the errors | The dashboard showed the error rate for all cards together, so the failing type was hidden |
| Human error | The console offers "delete" beside "restart" and asks for no confirmation |
| Support failed to tell us | Support has no way to page the on-call engineer |

The right column gives you something to change. If a sentence contains a person and the word "should", rewrite it.

## Follow-up work that really gets done

Writing the document is the easy half. Google's workbook quotes its own head of reliability, Ben Treynor Sloss: "[all postmortems which follow a user-affecting outage must have at least one P[01] bug associated with them](https://sre.google/workbook/postmortem-culture/)." In other words, at least one task must be urgent. Atlassian asks for [a ticket, an owner and a deadline for each corrective action](https://www.atlassian.com/incident-management/postmortem/templates). Google's engineers even wrote [a separate paper](https://research.google/pubs/pub45906/) on how to plan and finish these tasks.

Our rule for small teams has three parts:

1. **Five tasks at most, and one of them within a week.** Ten tasks are a wish list.
2. **They go into the normal backlog, with a tag.** A list inside the document is forgotten when the document is closed.
3. **No new feature work for the owning team while an overdue task from a SEV-1 is open.** That needs the agreement of a manager before the next outage, so ask now.

Once a month, count the open tasks from reviews and how many are late. If that number grows for three months, write fewer tasks.

## Which tools write the first draft

Incident tools keep the timeline while you work, and some write a first version of the review from it. That saves the search through chat logs. It doesn't find the causes for you.

| Tool and plan | What the plan includes | Price per person a month |
|---|---|---|
| [Rootly](https://rootly.com/pricing) Incident Response | Retrospectives with AI drafts | $20 |
| [Zenduty](https://www.xurrent.com/pricing/incident-management-response), every plan | Postmortems written by AI | from $5, up to five users |
| [incident.io](https://incident.io/pricing) Team | Postmortem editor in its basic form | $15 |
| [FireHydrant](https://firehydrant.com/pricing/) Pro | One retrospective template | $25 |
| [PagerDuty](https://www.pagerduty.com/pricing/incident-management/) Professional | Post-incident reviews | $21, five users |
| [Jira Service Management](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-post-incident-reviews/) | Reviews from the Premium plan on | [$61.60 by the month](https://leanzero.net/blog/jira-service-management-cost-per-agent) |

Prices are for annual billing where the vendor offers it, except for the Jira price. The [directory of incident management tools](https://devopsresearch.com/directory/incident-management/) compares all 14 products. With fewer than two serious incidents a month, the Word file and your ticket system are enough.

## When a full review isn't worth it

Google's book lists the events that call for a postmortem: [downtime above a set limit, any loss of data, a rollback or rerouting by the engineer on call, a slow resolution and a fault that monitoring missed](https://sre.google/sre-book/postmortem-culture/). It adds that anyone affected may ask for one. Set the limits before the next incident.

| What happened | Our suggestion |
|---|---|
| SEV-1 or SEV-2, or any loss of data | Full review, 45 minutes |
| SEV-3 that came back within a month | Full review, because the first fix didn't work |
| Customers told you before monitoring did | Half a page on detection only |
| A near miss | Half a page: what stopped it, and would that work again? |
| Any other SEV-3 or SEV-4 | A note in the ticket |

The [severity table](https://devopsresearch.com/incident-management/severity-levels/) helps you to sort them. Then read the finished review once more after three months. "[An unreviewed postmortem might as well never have existed](https://sre.google/sre-book/postmortem-culture/)," says the same book, and that goes for the follow-up tasks as well. If you report recovery times, take the start and end from this document and see [what MTTR hides](https://devopsresearch.com/incident-management/mttr/).
