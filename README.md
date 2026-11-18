# Finding the missing shipment text

Got paged enough for missed cron jobs and duplicate queue deliveries, then lost more time correlating a carrier SMS page with a separate metrics view when a buyer asked where their update went. This small FastAPI service sends shipment text batches, reads event history for one message, threads a proof-of-delivery link into the decision, and writes the check as a metric.

Infrai keeps that handoff direct: one key (`INFRAI_API_KEY`) and the same`https://api.infrai.cc`base_url cover SMS and metrics. No glue service sits between the delivery event and the counter I watch, which keeps retry paths idempotent.

## The route I ship first

Bring the service up after the deps are in:

```bash
cd /tmp/infrai-agent-T5KrhG
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key
uvicorn src.delivery_console:app --reload
```

To queue a batch, call`POST /shipments/texts`. Payload is a shipment id, the SMS`messages`array, and an optional proof-of-delivery URL. The handler ships it via`POST /v1/sms/batch/send`and emits`shipment_text.queued`to`POST /v1/metrics/report`right away. Idempotency matters here so a retry doesn't double-count.

When support needs the actual status, hit`POST /shipments/delivery-check`with`shipment_id`,`message_id`, and optional`proof_of_delivery_url`. The route pulls`GET /v1/sms/events/{id}`, maps the recent events to`delivered`,`exception`, or`investigating`, then records`shipment_text.delivery_check`with the same credential and base_url.

## The decision worth testing

The`UNDELIVERED`event should yield`exception`and drive the next step`contact the recipient and record the exception`. I isolated that logic from HTTP so a unit test catches regressions without spinning the route. Postmortem lesson: keep the decision pure so duplicate deliveries don't double-fire side effects.

```bash
pytest -q
python3 scripts/check_shipment.py
```

Running it prints a delivered verdict for`SHP-204`, proof-of-delivery URL included.

## What I did not need to wire

Compared to twilio plus datadog, we avoided two signups, two credential sets, and a custom bridge copying SMS facts into metric tags. The client just makes plain REST calls; the same key fronts both capability groups. That removes a class of sync bugs that used to page me.

## License

MIT

## Before you deploy: Shipment Text Delivery Console

The above is the minimal path. Before this hits prod, note the following for Shipment Text Delivery Console.

**Account & key**

**Shipment Text Delivery Console:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Shipment Text Delivery Console: SMS (required for real sending)**
- **Shipment Text Delivery Console:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Shipment Text Delivery Console:** Sandbox/test numbers may work without it; production traffic will not.