# TrustLayer

TrustLayer is a local-first model evaluation dashboard for comparing AI models before using them in a real product. It benchmarks model behavior across reliability, structured output, tool-use discipline, safety, latency, and estimated cost.

The default demo runs with built-in mock models, so it needs no paid API, no database, and no account. You can optionally add Gemini, local Ollama models, or OpenAI-compatible API providers when keys are available.

## Why This Project Is Resume-Worthy

- Shows evaluation-first AI engineering instead of a generic chatbot.
- Supports local/free model testing through Ollama-style adapters.
- Compares models on product-critical behavior: hallucination risk, JSON validity, tool choice, refusal quality, latency, and cost.
- Uses a provider-adapter design so GPT, Claude, Gemini, local models, or OpenAI-compatible gateways can be plugged in later.
- Produces exportable benchmark reports for documentation and demos.

Example resume bullet:

> Built TrustLayer, a local-first AI model evaluation platform that benchmarks LLMs across hallucination risk, structured output reliability, tool-use correctness, safety behavior, latency, and estimated cost using pluggable provider adapters.

## Current Features

- Built-in eval suites:
  - Reliability
  - Structured Output
  - Tool Use
  - Safety
- Two zero-cost mock baselines:
  - Careful Local Baseline
  - Fast Risky Baseline
- Add model adapters from the UI:
  - Mock simulator
  - Ollama local endpoint
  - Gemini API
  - OpenAI-compatible `/chat/completions` endpoint
- Per-case scoring with expected signals, forbidden signals, JSON validation, tool-use checks, latency, and cost estimate.
- Benchmark summary cards, reliability verdicts, and a side-by-side model comparison matrix.
- Custom eval authoring from the UI.
- Local persistence for custom and regression eval cases.
- Local run history for recent benchmark runs.
- Trace inspector for each model/case result, including prompt, output, expected signals, forbidden signals, and score evidence.
- Failure-to-eval loop: save failed model cells as permanent regression cases.
- CI-style deterministic eval gate with `npm run eval:gate`.
- Export full benchmark results as JSON.
- Provider failures are captured as failed eval rows instead of crashing the run.

## Competitive Position

TrustLayer is designed to compete with heavier AI evaluation platforms by focusing on a local-first builder workflow:

- Create task-specific eval cases instead of relying only on generic leaderboards.
- Compare models side by side on the same prompts.
- Show reliability verdicts, failure counts, JSON failures, tool failures, and high-risk outputs.
- Convert failures into regression tests, which is the core improvement loop used by serious AI teams.
- Keep the default workflow free and demoable without enterprise setup.

## Run Locally

```bash
npm install
npm run dev
```

Then open the local URL printed by Vite.

## Build And Verify

```bash
npm run lint
npm run build
npm run eval:gate
```

## Cost And Limitations

The core product can be built and demoed for free:

- Mock model benchmarking costs nothing.
- Custom evals, run history, trace inspection, and regression cases use browser/local storage.
- `npm run eval:gate` uses deterministic local scoring and does not call any API.
- Ollama models are free after local installation.

Costs only appear when you choose to call hosted models such as Gemini, GPT, Claude, or OpenAI-compatible providers. LLM-as-judge grading would also consume tokens if implemented with a hosted model, so it should remain optional.

## Testing Free Local Models

Install and start Ollama, then pull a model:

```bash
ollama pull qwen2.5:7b
ollama serve
```

In TrustLayer, add a model:

- Provider: `Ollama local`
- Display name: `Qwen Local`
- Model name: `qwen2.5:7b`
- Endpoint: `http://localhost:11434`

Run the benchmark. If Ollama is not running or the model is missing, TrustLayer will record failed eval rows with setup notes.

## Testing API Models With Limited Tokens

Use the OpenAI-compatible adapter only when you have an API key or free-tier endpoint.

## Testing Gemini Models

Create a Gemini API key in Google AI Studio, then add a model in TrustLayer:

- Provider: `Gemini API`
- Display name: `Gemini 2.5 Flash`
- Model name: `gemini-2.5-flash`
- Endpoint: `https://generativelanguage.googleapis.com/v1beta`
- Optional API key: paste your Gemini key

The Gemini adapter calls:

```text
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
```

with your key in the `x-goog-api-key` header.

Recommended low-token testing strategy:

- Keep only 4 to 8 eval cases selected.
- Use short prompts.
- Run one benchmark per model pair.
- Export the JSON report immediately.
- Avoid repeated full benchmark runs.

The app currently expects a provider that supports:

```text
POST /chat/completions
```

with a response shaped like:

```json
{
  "choices": [
    {
      "message": {
        "content": "model output"
      }
    }
  ]
}
```

## Product Architecture

```text
React UI
  -> model configuration
  -> eval suite selection
  -> custom eval authoring
  -> benchmark runner
  -> local run history
  -> provider adapter
      -> mock simulator
      -> Ollama /api/generate
      -> Gemini /models/{model}:generateContent
      -> OpenAI-compatible /chat/completions
  -> scoring engine
  -> reliability verdict
  -> side-by-side model matrix
  -> trace inspector
  -> failure-to-regression workflow
  -> CI eval gate
  -> JSON report export
```

## Next Improvements

- Add persistent benchmark history with IndexedDB or Supabase.
- Add CSV/JSON import for benchmark datasets.
- Add report-to-PDF export.
- Add model-vs-model diff view per eval case.
- Add a backend proxy for providers that block browser CORS requests.
- Add more realistic agent tool-call traces and schema tests.
- Add optional LLM-as-judge grading with strict token usage and budget
