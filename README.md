# ReviewGuard

**Review integrity workbench** · Flask · BERT · Graph neural network

A five-star review says *“Best ever! Highly recommend!”* Another describes how the battery held up after three weeks of commuting. ReviewGuard lets you compare the signals behind those reviews, see where the models disagree and decide which entries deserve a closer look.

[Live demo](https://ml-project-reviewguard.onrender.com/) · [Run locally](#run-locally) · [Read a verdict](#read-a-verdict) · [API](#api) · [Deployment](DEPLOYMENT.md)

![ReviewGuard interface](static/screenshot.png)

## Explore the live site

Open the [ReviewGuard demo](https://ml-project-reviewguard.onrender.com/) and choose **Open Workbench**. The landing page presents the BERT, graph and heuristic signals, then explains the three possible verdicts. Use **Performance** to inspect the displayed evaluation material and **Docs** for the site's guide. Check the model status and backend fields when interpreting a result, since availability can differ between deployments.

The site describes a hybrid score of 65% BERT, 35% graph analysis and a heuristic boost. Strong disagreement produces **UNVERIFIABLE**, prompting human review. Its example percentages and training figures describe the project and should not be treated as a guarantee for every review.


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
