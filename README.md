# PO Line Item Matching — Order Entry Automation

An NLP-based proof of concept for matching industrial supplies purchase order (PO) line descriptions to catalogue SKUs. The project combines customer part-number cross-references, TF-IDF retrieval, sentence embeddings, product attributes, supervised reranking, and confidence-based routing to estimate how much order-entry work can be automated while keeping the wrong-match rate at or below 2%.

This repository accompanies a DBIM mini use case for an industrial supplies distributor. The data is synthetic and the results are retrospective planning estimates, not validated production performance.

## Problem

An order-entry team manually interprets abbreviations, dimensions, materials, grades, finishes, and customer-specific part numbers before selecting a catalogue SKU. The target scenario is approximately 41,700 order lines per month, with about 1,400 manual-entry hours and a 2.2% wrong-shipment rate.

The project asks:

- Which factors make SKU matching difficult?
- How accurately do text-only retrieval baselines identify the correct SKU?
- Can local and hosted language models extract product attributes reliably?
- Can a hybrid matcher improve baseline performance?
- Which lines can be routed to automatic matching while maintaining a 2% maximum wrong-match rate?
- How much can the 25,000-line pending backlog be automated?

## Approach

The main notebook implements the following workflow:

1. **Problem framing** — completes the DBIM situation, complication, question, source-of-truth, success definition, and stakeholder canvas.
2. **Data validation** — checks catalogue, cross-reference, gold attribute, and order-line data integrity.
3. **EDA** — examines description complexity, missing attributes, near-duplicate catalogue SKUs, wrong shipments, and operational workload.
4. **Text preprocessing** — normalizes abbreviations, units, punctuation, dimensions, and industrial terminology.
5. **Time-based evaluation** — uses earlier orders for training and later orders for validation and testing.
6. **Baseline matching** — compares word-level TF-IDF, character-level TF-IDF, and sentence embeddings.
7. **Attribute extraction** — evaluates structured attribute extraction on 1,000 gold descriptions.
8. **Hybrid reranking** — combines customer cross-reference matches, text retrieval, historical matching patterns, and supervised attribute features.
9. **Confidence routing** — sends only sufficiently reliable predictions to automatic handling and routes uncertain lines to human review.
10. **Backlog prediction** — generates SKU and routing decisions for pending PO lines.

## Repository Contents

| File | Description |
|---|---|
| `MUC03_Annapurna.ipynb` | Main end-to-end notebook containing analysis, matching models, evaluation, routing, and business recommendation |
| `MUC03_Catalogue.csv` | 15,351 catalogue items and product attributes |
| `MUC03_Customer_Cross_Reference.csv` | Customer-specific part numbers mapped to catalogue SKUs |
| `MUC03_Attribute_Gold_Set.csv` | 1,000 descriptions with hand-checked product attributes |
| `Annapurna_MUC03_Pending_Predictions.csv` | Final pending-line predictions and `auto`/`human` routing labels |
| `MUC03_Annapurna.pptx` | Presentation summarizing the analysis and recommendation |
| `MUC03_Path3_PO_Line_Matching 1.docx` | Original use-case brief and assignment requirements |

## Key Results

The notebook reports the following **experimental scenario results**:

- Baseline word TF-IDF top-1 accuracy: **53.23%**
- Hybrid matcher top-1 accuracy: **61.34%**
- Hybrid improvement over the baseline: **8.11 percentage points**
- Test auto-match accuracy: **97.99%**
- Experimental test wrong-match rate: **2.01%**
- Conservative exact cross-reference pilot wrong-match rate: **0.00%**
- Deployment scenario automation coverage: **1.65%**
- Estimated 688 automatic lines and 47.78 hours saved per month
- 432 of 25,000 pending lines routed to automatic matching; 24,568 routed for human review

These numbers should not be treated as guaranteed deployment outcomes. The notebook explicitly separates later holdout results from a conservative retrospective pilot and warns that pending-line accuracy remains unknown until corrected SKUs are available.

## Prediction Format

`Annapurna_MUC03_Pending_Predictions.csv` contains the required prediction columns:

```text
line_id,predicted_sku,route
L3225001,SKU1100966,human
```

- `line_id` — pending PO line identifier
- `predicted_sku` — matched catalogue SKU
- `route` — `auto` or `human`

## Running the Notebook

### 1. Create an environment

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter scikit-learn sentence-transformers google-genai requests pandas numpy matplotlib seaborn tqdm joblib ipython
```

### 2. Start Jupyter

```bash
jupyter notebook MUC03_Annapurna.ipynb
```

The notebook can run the routine matching workflow without a hosted LLM API key. LLM evaluation is optional:

- Install and start Ollama and ensure `qwen2.5:1.5b` is available for local inference.
- Set `MUC03_RUN_LLM=1` to run the LLM benchmark.
- Provide an eligible free-tier Gemini API key only if you want to run hosted inference.
- Set `MUC03_RUN_LLM=0` to read existing LLM checkpoints without making new calls.

API limits, unavailable services, and quota state are recorded rather than treated as valid model results.

## Recommendation and Controls

The notebook recommends that text predictions remain under human review while exact customer cross-reference matches are piloted under supervised control.

Before deployment:

- validate the policy on fresh, independently labeled matched lines;
- continuously monitor automatic wrong-match rate;
- suspend automation if the 2% limit is exceeded;
- route ambiguous descriptions, unknown customer part numbers, and low-confidence predictions to people;
- confirm infrastructure, maintenance, and labor-cost assumptions;
- track model versions, prompt versions, and confidence thresholds.

## Limitations

- The catalogue and order lines are synthetic.
- Pending lines have no ground truth, so their final accuracy is unknown.
- The experimental policy was reviewed retrospectively on test data rather than in an independent live pilot.
- The LLM benchmark is not presented as complete when the local or hosted model could not be run successfully.
- Production wrong-shipment rates and cost savings must be measured from real operations.

## License

No license is currently specified in this repository. No permission is granted to reuse or redistribute the project code or data outside the repository owner's applicable terms.
