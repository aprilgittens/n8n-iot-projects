# Focus Mode

Protect your deep work without missing what's urgent. A Nod prompt starts a focus session, and while it's active, n8n reads your incoming email, classifies each message by urgency, and turns on a Philips Hue bulb when something needs your attention. Everything else waits until you're done.

**Blog post:** [The Ambient Inbox: Building an Intelligent Notification System with Nod and Philips Hue](https://blog.n8n.io/the-ambient-inbox-building-an-intelligent-notification-system-with-nod-and-philips-hue/?utm_source=github&utm_medium=referral&utm_campaign=2026_q4_glob_devrel-iot_content) · **Video:** [Coming Soon](https://www.youtube.com/@prettywiredbuilds)

**Focus Mode Workflow**

![Focus Mode Workflow](assets/focus-mode-workflow.png)

**Email Triage Workflow**
![Email Triage Workflow](assets/email-triage-workflow.png)

## How it works

1. You ask Nod to start focus mode.
2. The **Focus Mode** workflow creates a focus session in a data table (start time, end time, `enabled: true`) and publishes the **Email Triage** workflow.
3. **Email Triage** polls Gmail every minute. Each new email goes to a Text Classifier that labels it *urgent* or *not urgent*.
4. Urgent emails turn the Hue bulb pink for 30 seconds, then turn it off.
5. When the session's end time arrives, Focus Mode unpublishes Email Triage (polling and classification stop) and updates the data table with the time the session ended.

## What you'll need

**Hardware**
- Philips Hue color bulb
- Philips Hue Bridge

**Services and credentials**
- **Nod**: to run the focus mode workflow via the n8n MCP server
- **Gmail**: to watch for new email (Gmail Trigger)
- **Anthropic** (or another LLM provider): the model behind the Text Classifier. This workflow uses Claude Sonnet 5.
- **Philips Hue**: to control the bulb
- **n8n API access**: to publish and unpublish the Email Triage workflow

**Essential nodes used**
From [10 Essential Nodes for Automating the Physical World](https://blog.n8n.io/10-essential-nodes-for-automating-the-physical-world/?utm_source=github&utm_medium=referral&utm_campaign=2026_q4_glob_devrel-iot_content):
- **Philips Hue**: turns the bulb on (pink) and off
- **Wait**: holds the light for 30 seconds, and holds Focus Mode until the session expires

## Files

| File | Description |
|---|---|
| `workflows/focus-mode.json` | Receives the request from Nod, manages the focus session, and publishes/unpublishes Email Triage |
| `workflows/email-triage.json` | Polls Gmail, classifies emails, and signals urgent ones with the Hue bulb |
| `Nod-rules/` | Nod rule that triggers the Focus Mode workflow |
| `data-tables/focus-state.md` | Columns and types for the focus session table |

## Setup

1. **Create the data table** following the instructions at [`data-tables/focus-state.md`](data-tables/focus-state.md) for step-by-step setup and the expected values.
2. **Import both workflows** from `workflows/` (**⋯ → Import from File**).
3. **Reconnect credentials** on the Gmail Trigger, Text Classifier model, and Philips Hue nodes.
4. **Point Focus Mode at Email Triage.** In the Focus Mode workflow, open the **Publish Email Triage Workflow** and **Unpublish Email Triage Workflow** nodes. In each one, select your n8n API credential (create one first if you don't have it), then select your imported Email Triage workflow.
5. **Set your light.** Choose your bulb in both Philips Hue nodes. The "on" node sets pink using CIE xy coordinates; change them for a different color.
6. **Define "urgent."** Edit the category descriptions in the Text Classifier. Be specific about senders, keywords, or situations that should count. This is the most important setting in the project.
7. **Create the Nod rule** from `Nod-rules/` by messaging Nod directly in the Nod chat window.
8. **Publish Focus Mode** (leave Email Triage unpublished; Focus Mode handles that), then ask Nod to start a short test session and send yourself an urgent-sounding email.

## Make it your own

- **Add categories.** Give each one its own light color: messages from your manager, customer escalations, meeting changes, replies you've been waiting on.
- **Swap the source.** Feed Slack messages, support tickets, or calendar events into the same classifier-and-light pattern.
- **Change the signal.** Use a different light, a smart plug, a desk display, or a smartwatch notification.
- **End early.** Add a second Nod skill that ends the current session before its scheduled end time.

## Cost and observability notes

**Cost:** Every email that reaches the Text Classifier is a model call. Email Triage only runs during focus sessions, which avoids most of that cost. To lower it further:
- Add an IF or Filter node before the classifier to skip newsletters and automated senders.
- Send only the subject and enabled Simplify in the Gmail trigger.
- Test whether a smaller, cheaper model classifies accurately enough.

**Observability:** To improve classification over time, log each decision (subject, sender, category, timestamp) to a data table. Review it after a few sessions, look for misclassified senders or keywords, and refine the category descriptions or add examples. n8n's execution history and evaluation tools can help you test changes against real emails.
