# Fly.io starter

A Node server (no framework, `node:http`) with Logika's enhancer (`logika-otel`) started at the top of `server.mjs`: it sends spans in batches, ends its instance cleanly when Fly.io stops the process, and takes the commit from `LOGIKA_COMMIT`, set at deploy. The ledger, `logika.json`, declares one event, `order`, whose amount must be positive. Any language with an enhancer runs on Fly.io the same way.

## Set it up

You need the `logika` CLI (`curl -fsSL https://logika.host/install.sh | sh`) and a Logika account. In a clone of this repository:

```sh
logika login      # pick or create a project: its id goes into logika.json, a token into .env
logika sync       # send the starter's ledger, so what the app sends is judged by it
logika api keys create '{"ledger": "starter", "env": "prod"}'   # its secret is the app's key
```

```sh
fly launch --no-deploy                                  # names the app and picks a region in fly.toml
fly secrets set OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer%20ls_…"
fly deploy --env LOGIKA_COMMIT=$(git rev-parse HEAD)
```

Idle Machines stop (`auto_stop_machines`) and start on the next request; the enhancer ends each one's instance on Fly's SIGINT.

## Try it

```sh
curl -X POST https://<your-app>.fly.dev/orders -d '{"amount": 12.5}'   # an order
curl -X POST https://<your-app>.fly.dev/orders -d '{"amount": -3}'     # an order the ledger refuses
```

Within five minutes the console shows the second as an issue, `order: amount must be > 0`, and `logika query` lists it for your coding agent. `logika init` adds the agent's hooks and skills when you build on the starter.

Guide: https://logika.host/docs/fly/
