# Installation Request Alerts | n8n + Slack

**Every installation request reaches the team in Slack, with urgent jobs clearly marked.**

![n8n workflow](images/workflow.png)

## The problem

Service businesses often collect installation requests through a form, then someone has to check each one by hand. Urgent jobs are easy to miss, and customers wait longer for a reply.

## The solution

This n8n workflow checks the customer's preferred date and posts the full request to Slack. The team can see at a glance which jobs need attention first.

```mermaid
flowchart LR
    A[Customer submits form] --> B{Preferred date within 7 days?}
    B -->|Yes| C[Urgent Slack alert]
    B -->|No| D[Normal Slack alert]
```

## Result in Slack

![Urgent and normal Slack alerts](images/slack-alerts.png)

## Features

- **Urgency check:** requests for the next 7 days are marked as urgent
- **Full customer details:** name, email, phone, preferred date and message in one alert
- **Past date warning:** flags a date that has already passed, so the team can confirm it
- **Automatic retry:** tries up to 3 times if Slack does not respond
- **No lost requests:** urgent and normal requests both reach the team

## Built with

n8n, n8n Forms, Slack API

## Set up

1. Download `n8n-slack-automation-v2.json` and import it into n8n.
2. Create a Slack app with the bot scopes `chat:write`, `channels:read` and `groups:read`.
3. Add the bot token as a Slack credential in n8n.
4. Select your channel in both Slack nodes, then invite the bot to that channel.
5. Submit one test request for this week and one for next month.

The time zone is set to `Asia/Karachi`. Change it in the workflow settings if needed.

## Can be adapted for

- Repair and maintenance requests
- Appointment and quote requests
- Website lead alerts
- Support tickets
- Saving requests to a CRM or Google Sheets

---

*This is a demo project. All data shown in the screenshots is fictional.*
