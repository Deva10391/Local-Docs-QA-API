# Local Docs Q&A API
*(was: CloudShip GenAI Service)*

## What it does
Answers questions from your own documents using a model on your own computer. No API key, no cloud bill.

## Result (load test, local CPU)
- 442 requests, 0 failures
- 46 ms p95 reply time
- 99.9% of replies came from the cache

Read this as the fast path: the cache was warm and all 120 questions were rewordings of one topic. A brand-new answer takes seconds.

## How it works
Question → check key and rate limit → look for a similar earlier question → if found, return it; if not, fetch the top 4 document pieces → model answers from them or says "I don't know" → save → log the time.

## Built with
Python, FastAPI, Ollama (qwen2.5:3b), Qdrant, LangChain, Locust, Docker

## Run locally
```bash
docker compose up -d --build                                  # qdrant + app (+ ollama container)
docker compose exec ollama ollama pull qwen2.5:3b             # skip if you use host Ollama
until curl -sf localhost:6333/healthz >/dev/null; do sleep 2; done
until curl -sf localhost:8080/health >/dev/null; do sleep 2; done
docker compose cp kb/. app:/srv/kb
docker compose exec app python -m app.ingest ./kb             # runs inside the container, no host Python needed
curl -X POST localhost:8080/query -H "x-api-key: dev-key" -H "Content-Type: application/json" -d '{"q":"How do I reset my password?"}'
```
Do not type `<placeholders>`: the shell reads `<` as redirection.

### Use the Ollama you already have (skip the container)
```bash
docker compose stop ollama
cat > docker-compose.override.yml <<'E'
services:
  app:
    environment:
      OLLAMA_URL: http://host.docker.internal:11434
    extra_hosts:
      - "host.docker.internal:host-gateway"
E
docker compose up -d --no-deps qdrant app
```
If the host Ollama listens only on `127.0.0.1`, start it with `OLLAMA_HOST=0.0.0.0 ollama serve`.

## Load test
Raise the rate limit for the test (`RATE_PER_MIN: "100000"` under `app.environment` in the override file), then:
```bash
T=$(date -u +%Y-%m-%dT%H:%M:%S)
mkdir -p results
API_KEY=dev-key locust -f loadtest/locustfile.py --host http://localhost:8080 --headless -u 5 -r 1 -t 3m --csv=results/results
docker compose logs app --no-log-prefix --since "$T" | grep '^{"src"' > q.log
python - <<'E'
import json,csv
r=[json.loads(l) for l in open("q.log")]
L=sorted(x["latency_ms"] for x in r)
f=[row for row in csv.DictReader(open("results/results_stats.csv")) if row["Name"]=="Aggregated"][0]
print("failures",f["Failure Count"],"of",f["Request Count"],"| p95 ms",L[int(.95*len(L))-1],"| cache %",round(100*sum(x["src"]=="cache" for x in r)/len(r),1))
E
```
Quote a result only if `failures` is 0.

## Limits
- The model licence (Qwen research) is non-commercial; swap to an Apache 2.0 model for commercial use.
- The rate limiter resets on restart.
- Small model: answers can be wrong or too cautious.
