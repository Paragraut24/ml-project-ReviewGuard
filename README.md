<div align="center">

# ReviewGuard

**100% HYBRID DETECTOR SYSTEM**

## Don't Trust the Rating.<br>Trust the Analysis.

BERT semantic analysis · Graph neural network · Heuristic signals

[Open Workbench](https://ml-project-reviewguard.onrender.com/workbench) · [Performance](https://ml-project-reviewguard.onrender.com/reports) · [Docs](https://ml-project-reviewguard.onrender.com/docs)

</div>

> **Analysis report** · The landing page pairs its headline with a sample review and four signal cards for BERT, GNN, heuristic score and divergence. The sample is an illustration. Run your own review in the workbench for its result.

ReviewGuard examines product reviews for patterns that may indicate manipulation. The [live site](https://ml-project-reviewguard.onrender.com/) presents a three-layer detector and lets you analyze a single review, a batch, or reviews from a supported product page.

## Three layers. One verdict.

| Layer | Signal |
| --- | --- |
| **BERT · Semantic** | Reviews the wording and context of the text. |
| **GNN · Behavioral** | Adds a graph-based score using the project's review graph. |
| **Heuristic engine** | Adjusts the score for patterns such as repeated words, excessive punctuation and vague superlatives. |

The scoring pipeline combines **65% BERT + 35% GNN**, then adds a heuristic boost. The [landing page](https://ml-project-reviewguard.onrender.com/) shows example analyses and model comparisons. Visit [Performance](https://ml-project-reviewguard.onrender.com/reports) for the project's displayed evaluation material.

## Not just FAKE or GENUINE.

| Verdict | What it means |
| --- | --- |
| **FAKE** | The combined fraud risk score exceeds 0.35 and the models broadly agree. |
| **GENUINE** | The score is 0.35 or lower and the models broadly agree. |
| **UNVERIFIABLE** | The BERT and GNN scores differ by at least 0.35, so the review needs a closer look. |

These are model outputs for review triage. They do not establish the identity or intent of a reviewer. Check the model backend in the result, since a deployment can use a fallback when BERT is unavailable.

## Analysis Workbench

The [workbench](https://ml-project-reviewguard.onrender.com/workbench) has an **Evidence Input Buffer** beside a **Verdict Status** panel. Paste a review, optionally select a star rating, and choose **Execute Trace**. The panel shows the verdict, confidence, BERT, GNN and heuristic scores, plus model agreement and divergence.

**Sample Test Cases** offer Fake Review, Genuine Review, Unverifiable and Spam Signals examples. Use the sidebar for **Reports**, **Docs** and **Settings**. Batch and product analysis are also available through the app and API.

The landing page's sample report and a workbench run can show different numbers. Check each result's model status and backend when interpreting it.

## Run locally

Use Python 3.11 in a virtual environment. The commands below use a macOS or Linux shell.

```bash
git clone https://github.com/Paragraut24/ml-project-ReviewGuard.git
cd ml-project-ReviewGuard
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open the [workbench](http://127.0.0.1:5000/workbench). Try the two reviews below as a batch, leaving a blank line between them.

```text
Best ever! Highly recommend!

After three weeks of commuting, I get about six hours per charge.
The left earbud sometimes disconnects when I switch devices.
```

### Check which models ran

The base install lets you explore the interface. **A fresh clone lacks BERT weights.** If BERT fails, the app substitutes a fixed text score of 0.50 and continues with graph and heuristic scoring. Check [system status](http://127.0.0.1:5000/api/system-status) and inspect `model_backend` and `bert_warning` in each prediction.

| `MODEL_BACKEND` | Setup before starting Flask |
| --- | --- |
| `local` | Install `requirements.local-ml.txt` and place compatible fine-tuned weights in `bert_model/` as `model.safetensors` or `pytorch_model.bin`. |
| `pipeline` | Install the local ML dependencies and set `HF_MODEL_ID` and `HF_TOKEN` for the Hugging Face model. |
| `hf_api` | Configure the hosted model using [the environment example](.env.example). Review text can leave your machine in this mode. |

Export settings in the shell that starts Flask. Keep tokens private. The default `auto` mode selects the hosted API on Render, otherwise local weights when present and the pipeline when absent.

## Read a verdict

[The scoring code](app.py) combines 65% of the BERT score with 35% of the [graph score](gnn_inference.py), adds a heuristic adjustment and caps the result at 1.

| Condition, evaluated in order | Verdict |
| --- | --- |
| Model scores differ by at least 0.35 | **UNVERIFIABLE** |
| Combined score exceeds 0.35 | **FAKE** |
| Remaining cases | **GENUINE** |

The API field `confidence` reports the combined risk score as a percentage. A low value means lower estimated fraud risk. Treat these labels as leads for human review. A score alone cannot establish who wrote a review or why.

## API

```bash
curl http://127.0.0.1:5000/predict \
  -H 'Content-Type: application/json' \
  -d '{"review":"The left earbud disconnects when I switch devices.","rating":3}'
```

Inspect `reasons`, `bert_score`, `gnn_score` and `divergence` alongside the verdict.

| Route | Input or purpose |
| --- | --- |
| `POST /bulk-analyze` | Send `reviews_text` with blank lines or `---` between reviews. Only the first 15 are processed. |
| `POST /scrape` | Send a product `url` and optional `max_reviews` (default 8, maximum 15). Results depend on page accessibility and markup. |
| `GET /health` | Check service availability. |
| `GET /api/gnn-status` | Inspect graph inference status. |

[Interactive documentation](http://127.0.0.1:5000/docs) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Proprietary license](LICENSE)
