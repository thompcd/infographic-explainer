# Switching image models on the Tiiny

There are two steps: the model has to be **loaded** on the device, and the request has to **name** it.

## Name the model

For this skill:

| How | Scope |
|---|---|
| `/infographic-explainer --model <id> ...` | One request |
| `export TIINY_IMAGE_MODEL="<id>"` | Every request |
| neither | `black-forest-labs/flux-3-image-klein` |

`--model` wins over the variable. For your own code, put the ID in the `model` field of `POST /v1/images/generations`.

The Tiiny does not load a model on demand: a request for one that isn't loaded fails with `model_not_found`.

## Load and unload

The simple way is the TiinyOS app.

It can also be scripted. These endpoints are what the app itself calls. They are **not a documented API** and may change in any TiinyOS update. They worked on the device tested in December 2026.

```bash
H="Authorization: Bearer $TIINY_API_KEY"
TIINY="http://<device-ip>"
ID="black-forest-labs%2Fflux-3-image-klein"   # the model ID with / written as %2F

curl -s -H "$H" "$TIINY/api/v1/models/running"                  # what is loaded, and its NPU share
curl -s -H "$H" "$TIINY/api/v1/models/?including_downloading=false"   # what is downloaded
curl -s -X POST -H "$H" "$TIINY/api/v1/models/$ID/launch" \
  -H "Content-Type: application/json" -d '{"model_id":"black-forest-labs/flux-3-image-klein"}'
curl -s -X POST -H "$H" "$TIINY/api/v1/models/$ID/stop"
curl -sN -X POST -H "$H" "$TIINY/api/v1/models/$ID/download/stream" -d ""   # progress as server-sent events
```

`launch` returns at once. Wait until the ID appears in `GET /v1/models` before sending requests.

## NPU budget

Each loaded model takes a share of the NPU, and the total must stay under 100%. Stop one before loading another if it won't fit. Shares are in the [benchmarks](benchmarks.md#summary); a large text model can take 47% or more by itself.

The skill never loads or unloads models for you, because other apps may be using them.
