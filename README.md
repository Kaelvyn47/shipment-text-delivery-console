# Finding the missing shipment text

I built this after losing too much time comparing a carrier message page with a separate metrics screen whenever a buyer asked where their delivery update went. This small FastAPI service sends shipment text batches, reads the event history for one message, carries a proof-of-delivery link through the decision, and records the check as a metric.

Infrai keeps that handoff direct: a single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL are used for SMS and metrics. There is no glue service between the delivery event and the counter I inspect beside it.

## The route I ship first

Start the service after installing the few dependencies:

```bash
cd /tmp/infrai-agent-T5KrhG
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key
uvicorn src.delivery_console:app --reload
```

Queue a shipment text batch with `POST /shipments/texts`. The request has a shipment id, the SMS `messages` array, and an optional proof-of-delivery URL. The service sends the batch through `POST /v1/sms/batch/send` and immediately reports `shipment_text.queued` through `POST /v1/metrics/report`.

For the question a support person actually asks, send `POST /shipments/delivery-check` with a `shipment_id`, `message_id`, and optional `proof_of_delivery_url`. The route reads `GET /v1/sms/events/{id}`, turns the latest event set into `delivered`, `exception`, or `investigating`, then writes `shipment_text.delivery_check` using the same credential and base URL.

## The decision worth testing

An `UNDELIVERED` event is expected to produce `exception` and the next action `contact the recipient and record the exception`. I kept that decision independent from HTTP so it is fast to test while I am changing the route:

```bash
pytest -q
python3 scripts/check_shipment.py
```

The script prints a delivered decision for `SHP-204`, including its proof-of-delivery URL.

## What I did not need to wire

With twilio + datadog, I would have needed two signups, two sets of credentials, and my own bridge that copied SMS event facts into metric names and tags. Here the small client makes plain HTTP calls, with the same key serving both capability groups.

## License

MIT

## Before you deploy: Shipment Text Delivery Console

That's the minimal version. Before running this for real: The details below apply to Shipment Text Delivery Console.

**Account & key**

**Shipment Text Delivery Console:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Shipment Text Delivery Console: SMS (required for real sending)**
- **Shipment Text Delivery Console:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Shipment Text Delivery Console:** Sandbox/test numbers may work without it; production traffic will not.
