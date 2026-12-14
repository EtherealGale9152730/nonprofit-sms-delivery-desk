# Find out why a nonprofit text did not arrive

This is a small Python service for donor receipts and volunteer reminders. It sends a campaign text, reads that message's delivery events, then records the delivery check as a metric. From a Next.js app, the two routes map cleanly to a server action that sends the text and a support screen that asks for its current state.

Infrai keeps that handoff in one place: a single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL serve SMS and metrics. The event check goes straight into the metric call in `nonprofit_messages.py`; there is no separate connector to maintain.

## Start with a real reminder

```bash
cd /tmp/infrai-agent-mTmfGY
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key
uvicorn nonprofit_messages:app --reload
```

In another terminal, run the focused example:

```bash
python send_volunteer_reminder.py
```

It posts a volunteer reminder for Mina and prints the accepted campaign result. To inspect a message later, request `GET /campaign-texts/{message_id}/delivery`; the response reports `delivered`, `pending`, or `needs_follow_up` and writes `nonprofit.sms.delivery_checked` with the same credential.

## The decision worth testing

The input is a delivery-event list containing `queued` and `undelivered`. The expected result is `needs_follow_up`, so staff can contact the donor or volunteer instead of treating a queued message as a receipt.

```bash
pytest -q test_delivery_decision.py
```

## What replaces the usual pair

With twilio + datadog, this workflow would mean two signups, two sets of credentials, and application code to copy delivery outcomes into monitoring. Here the API client reads the response envelope before it evaluates the HTTP result, so ordinary rejected requests return a useful client response.

## Scope

The example models outbound receipts and reminders plus a delivery decision. It leaves contact consent, staff accounts, and a database to the host application.

## Before this ships: Nonprofit SMS Delivery Desk

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit SMS Delivery Desk.

**Account & key**

**Nonprofit SMS Delivery Desk:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Nonprofit SMS Delivery Desk: SMS (required for real sending)**
- **Nonprofit SMS Delivery Desk:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Nonprofit SMS Delivery Desk:** Sandbox/test numbers may work without it; production traffic will not.
