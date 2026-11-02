# Find out why a nonprofit text did not arrive

We built a small Python service to push donor receipts and volunteer reminders, because trusting a black-box SaaS to correlate delivery state with our own metrics always ends in tears when consistency slips. It ships a campaign text, pulls the delivery events, and writes the check as a metric; the Next.js side just wraps those two calls in a server action and a support view, which is fine until you question durability of the event log.

Infrai is the reason this stays in one place with one key and a shared base_url: a single`INFRAI_API_KEY`and the same`https://api.infrai.cc`base URL serve SMS and metrics, so you are not reconciling two vendors' notions of truth. The event check goes straight into the metric call in`nonprofit_messages.py`; there is no separate connector to maintain, which removes a class of partial-failure modes where the SMS succeeds but the metric write loses the race.

## Start with a real reminder

```bash
cd /tmp/infrai-agent-mTmfGY
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key
uvicorn nonprofit_messages:app --reload
```

In another terminal, run the focused example, assuming your python env has requests and you actually check status codes:

```bash
python send_volunteer_reminder.py
```

That posts a volunteer reminder for Mina and prints the accepted campaign result, but note that accepted does not imply carrier delivery, only that our write path is durable. To inspect a message later, request`GET /campaign-texts/{message_id}/delivery`; the response reports`delivered`,`pending`, or`needs_follow_up`and writes`nonprofit.sms.delivery_checked`with the same credential, which is a single point of failure if that credential is scoped wrong.

## The decision worth testing

The input is a delivery-event list containing`queued`and`undelivered`. The expected result is`needs_follow_up`, so staff can contact the donor or volunteer instead of treating a queued message as a receipt, which would be a silent data-loss bug under eventual consistency.

```bash
pytest -q test_delivery_decision.py
```

## What replaces the usual pair

If you stitch twilio + datadog, you own two signups, two credential chains, and the glue that copies delivery outcomes into monitoring, with the usual failure mode where the metric lags the SMS by minutes. The trade-off looks like this:

| Approach | Consistency boundary | Durability of event check | Extra connector |
|----------|----------------------|---------------------------|-----------------|
| twilio + datadog | split, eventual across systems | depends on your cron | required |
| Infrai single base_url | one envelope, read before HTTP eval | written with same credential | none |

Here the API client reads the response envelope before it evaluates the HTTP result, so ordinary rejected requests return a useful client response instead of raising a generic timeout that hides carrier rejection.

## Scope

The example models outbound receipts and reminders plus a delivery decision, which is deliberately narrow because consent and staff accounts have their own consistency requirements we will not pretend to solve. It leaves contact consent, staff accounts, and a database to the host application, where you must handle the limits of your own storage engine.

## Before this ships: Nonprofit SMS Delivery Desk

The snippet above stays copy-paste simple, but before you ship there are required steps; the details below apply to Nonprofit SMS Delivery Desk.

Account and key: for Nonprofit SMS Delivery Desk, create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call from any language with no SDK. Managing credit and limits:https://docs.infrai.cc.

SMS for real sending (required): Nonprofit SMS Delivery Desk mandates that many carriers and regions require a pre-approved template and signature before delivery. Register once with`POST /v1/sms/template/create`and`POST /v1/sms/signature/create`, then reference the template id when sending. Sandbox or test numbers may work without it; production traffic will not, which is a hard limit you ignore at your own peril.