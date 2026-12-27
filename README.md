# MarineSparkLM-14B

A LoRA instruction fine-tune of [OceanGPT-basic-14B-v0.1](https://huggingface.co/zjunlp/OceanGPT-basic-14B-v0.1)
(Qwen2-14B architecture) for marine and offshore engineering question
answering, with optional retrieval-augmented generation (RAG) grounding
over a 10-theme corpus. A larger sibling of [MarineSparkLM-4B](https://github.com/mcschin1/MarineSparkLM-4B),
built the same way, on the same QA dataset and corpus, to measure whether a
bigger base model is worth the extra training/inference cost.

## Background

Two adapters were trained independently from the 14B base model, mirroring
the 4B project exactly:

1. **Continuation fine-tune** on the project's 10-theme marine-engineering
   corpus (original + a 2,013-document local PDF expansion), raw next-token
   prediction, no instruction structure.
2. **Instruction fine-tune** (this package) on the same 2,295 grounded
   question/answer pairs used for MarineSparkLM-4B (`data/qa_seed.jsonl`),
   loss masked to the answer tokens only -- the fix for the topic-drift
   failure mode continuation fine-tuning doesn't address.

**LoRA config:** rank 16, alpha 32, applied to the attention/MLP projection
layers (62.3M trainable params of 14.23B total, 0.44%), trained to
convergence with early stopping on held-out validation loss (best
checkpoint: val_loss 1.829, step 125 of a 300-step budget).

**Training cost:** the continuation fine-tune took roughly 2.6 days of
wall-clock time on a single DGX Spark GB10 (early-stopped at step 2600 of a
3000-step budget); the instruction fine-tune on top took 22 minutes. The 4B
equivalents took about 4.5 hours and 10 minutes respectively -- the 14B is
a substantially bigger investment for a modest, measured quality gain (see
below), not an obviously better choice for every use case.

## How it compares to MarineSparkLM-4B

Both adapters were scored on matched, apples-to-apples comparisons (same
held-out data, same prompts, same generation settings) -- full methodology,
raw generations, and results are in `eval/`:

- **Continuation adapters**, evaluated on the same held-out corpus val set
  (705 blocks): 14B val_loss 1.928 (perplexity 6.88) vs. 4B val_loss 2.048
  (perplexity 7.76) -- an ~11% perplexity improvement from the bigger base
  model. See `eval/continuation_comparison/`.
- **Instruct adapters**, evaluated on the same QA validation split (same
  random seed, so identical 229 held-out pairs): 14B best eval_loss 1.829
  vs. 4B best eval_loss 1.853. See `eval/instruct_comparison/`.
- **Generations on the 10 fixed marine-engineering prompts** (one per
  theme, see `eval/instruct_comparison/comparison.md`): instruction-tuning
  fixed the topic-drift problem for the 14B exactly as it did for the 4B --
  every prompt gets a direct, on-topic answer, including the
  ballast-water-treatment prompt that drifts off-topic on both base
  (non-instruction-tuned) models. The 14B's answers tend to be a bit more
  technically detailed (e.g. naming specific tradeoffs and numbers) without
  losing focus, but the difference is incremental, not dramatic.

**Bottom line:** a real, measured quality improvement over MarineSparkLM-4B,
at roughly 3.5x the parameter count, ~3.5x the weight size on disk, and a
much larger training-time investment. Reach for this one when the extra
quality margin matters more than inference cost/latency; otherwise the 4B
is the cheaper, nearly-as-good default.

**What this is not:** not a fully human-verified corpus (the QA dataset's
model-generated layer carries a small accepted amount of residual topical
noise, same as MarineSparkLM-4B), and not a verified source of engineering
fact -- check anything load-bearing independently.

## What's in this package

```
app.py                     Gradio web UI: "Marine corpus" tab (uses rag.py / TF-IDF by
                           default) + "Upload your own documents" tab (upload_rag.py)
rag.py                     TF-IDF retrieval over the corpus (used by app.py)
rag_dense.py               Dense (sentence-embedding) retrieval, not wired into the main tab
upload_rag.py              Per-session RAG over user-uploaded documents: dense retrieval
                           + cross-encoder reranker, feeding a 4-bit quantized backbone
build_dense_index.py       Rebuilds the dense index from rag/chunks.jsonl
adapter/best_adapter/      LoRA adapter weights (~249MB)
rag/                       chunks.jsonl, tfidf.npz, idf.npy, vocab.json, dense_embeddings.npy
                           (identical to MarineSparkLM-4B's -- same corpus, model-agnostic index)
data/qa_seed.jsonl         The 2,295 QA pairs the adapter was trained on (same as MarineSparkLM-4B)
eval/                      Matched comparisons against MarineSparkLM-4B's continuation and
                           instruct adapters (raw generations, loss/perplexity numbers)
requirements.txt
LICENSE
```

## How to run

**1. Requirements:** Python 3.10+, a CUDA GPU strongly recommended (the
base model is a 14B-parameter model; this is a much heavier load than
MarineSparkLM-4B -- expect ~28GB of GPU/unified memory for the main tab).

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Run the app:**
```bash
python app.py
```
This downloads `zjunlp/OceanGPT-basic-14B-v0.1` from Hugging Face on first
run (cached afterward in `~/.cache/huggingface`) and loads the LoRA adapter
from `adapter/best_adapter/`. Open the local URL Gradio prints (default
`http://127.0.0.1:7860`).

If you already have the base model downloaded locally, skip the download by
editing `BASE_MODEL_DIR` in `app.py` to point at it instead.

**4. Use it:** type a prompt, adjust generation settings if you like, and
check "Ground with retrieval (RAG)" for anything factual -- it retrieves
real passages from the corpus and primes generation with them before the
model answers.

### Loading the adapter in your own code

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

tok = AutoTokenizer.from_pretrained("zjunlp/OceanGPT-basic-14B-v0.1")
model = AutoModelForCausalLM.from_pretrained(
    "zjunlp/OceanGPT-basic-14B-v0.1", dtype="bfloat16", device_map="cuda"
)
model = PeftModel.from_pretrained(model, "adapter/best_adapter")
```

## Limitations

- The QA training set is partly model-generated, not fully human-verified
  (identical dataset to MarineSparkLM-4B).
- The adapter was trained independently of the base model's own tuning and
  of the continuation adapter -- not stacked with any other adapter.
- Not a verified source of engineering fact; treat outputs as domain-biased
  drafting assistance, not ground truth.
- The quality comparison against MarineSparkLM-4B is based on loss/perplexity
  and 10 fixed qualitative prompts, not a large-scale scored evaluation like
  MarineSparkLM-4B's two-round comparison against its own baselines.
