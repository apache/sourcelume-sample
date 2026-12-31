<!--
  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information regarding
  copyright ownership.  The ASF licenses this file to You under the
  Apache License, Version 2.0 (the "License"); you may not use this
  file except in compliance with the License.  You may obtain a copy
  of the License at

  http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->

# Apache Sourcelume Sample

**Tiny model, full provenance.** This repo trains a char-level language model
(so small it trains in seconds on a laptop CPU) and walks the complete
Sourcelume loop: dataset record → training → `TrainingProvenanceRecord` →
registry → query.

The point of the demo: the training record is **born from the training run**
with real token counts from `model/training-run.json` — not authored by hand.
A provenance record that says "model X was trained on dataset Y" is only
interesting if you can watch it happen.

## The five steps

```
git clone https://github.com/apache/sourcelume-sample && cd sourcelume-sample
make demo
```

1. **Dataset record** — `data/provenance-record.json` describes the bundled
   public-domain corpus (Alice's Adventures in Wonderland, 1865, Project
   Gutenberg ebook #11). The demo publishes this record itself: it bootstraps
   its own preconditions instead of assuming records it did not create.
2. **Train** — `src/train.py` trains a tiny char-level MLP (numpy only, no
   torch, no GPU) on the corpus and writes `model/training-run.json` with the
   honest numbers of the run.
3. **Record** — the trainer fills `model/provenance-record.json`: a
   `TrainingProvenanceRecord` referencing the dataset record by canonical
   record IRI, with tokens (characters per epoch) and `share: 1.0` from the
   actual run.
4. **Validate** — both records are validated twice: against the spec (JSON
   Schema + SHACL) and against the registry's `/records/validate` endpoint.
5. **Publish + query** — with a registry up, records are published via
   the Python plugin; `make query` asks `GET /records/{id}` for both records.
   `make demo-postgres` runs the full loop on the default PostgreSQL
   distribution (Docker only); `make demo-atlas` runs it on the Atlas stack.
   The model record's answer lists each `trainingData` entry together with the
   referenced dataset record's **current** status, looked up at read time
   (sourcelume-registry#22) — the registry answers "which datasets, in which
   state", instead of leaving the reader to resolve the references by hand:

   ```json
   "trainingData": [
     { "dataset": "https://sourcelume.apache.org/records/sample/gutenberg-alice-1865",
       "phase": "pretraining", "tokens": 20000, "share": 1.0, "recordStatus": "VALIDATED" }
   ]
   ```

   Nothing about the referenced records is stored on the model entity: a
   dataset published or corrected later shows up on the next read.

## Languages and derived datasets

`examples/language-derivation/` holds three **fictitious** records that
illustrate the fields added by spec PR #17:

| File | Shows |
|---|---|
| `source-fi.json` | `inLanguage` on a `ProvenanceRecord` |
| `derived-en.json` | `inLanguage` and `wasDerivedFrom`, pointing at `source-fi.json` |
| `training-en.json` | `trainingData[].inLanguage`, pointing at `derived-en.json` |

No such dataset, translation, model or training run exists. License, dates and
`disclosure` are placeholder values that make the records valid. The demo does
not publish them; `scripts/validate-records.py` only checks them against the
spec. They need a `sourcelume-spec` checkout with PR #17 or later: an older
spec accepts the new fields without checking them.

## Prerequisites

- Python 3.11+ and [uv](https://docs.astral.sh/uv/)
- For the registry steps: a built `sourcelume-registry` checkout next to this
  repo (the distribution jar under `target/quarkus-app/`, port 8082)
- For publishing: Docker (`make demo-postgres` uses the default PostgreSQL
  distribution) or the Atlas stack (`make demo-atlas`)

## What works today, and what deliberately does not

| Step | State |
|---|---|
| Dataset record: spec + registry validation | ✅ works today |
| Dataset record: publish | ✅ works on the PostgreSQL distribution (`make demo-postgres`, Docker only) and on the Atlas stack (`make demo-atlas`) |
| Training record: spec validation | ✅ works — validate against a `sourcelume-spec` checkout at `main` (PR #17 or later); set `SOURCELUME_SPEC` accordingly |
| Training record: plugin validate/publish | ✅ works with the plugin from `sourcelume-tooling` `main` (the pass-through came with sourcelume-tooling#1 and has been on `main` since sourcelume-tooling#3): the plugin forwards a record that is not a `ProvenanceRecord` as it is, and the registry judges it. Earlier plugin versions reject the record client-side. |
| Training record: query resolves its datasets | ✅ works — `GET /records/{id}` lists each `trainingData` entry with the referenced dataset record's current status, looked up at read time (sourcelume-registry#22); nothing is stored on the model entity |
| Training record: registry validate/publish | ✅ works — the registry validates it (`POST /records/validate` → `{"conforms": true}`) and accepts it (201, `VALIDATED`, stored as `sourcelume_model`) since sourcelume-registry#15. Direct call: `curl -X POST -H 'Content-Type: application/json' --data-binary @model/provenance-record.json .../records/validate`. |

This sample **builds on spec PR #10 as merged**: the training record type, the
type-dispatching validator and the record examples come from the spec's `main`.

## Honesty notes

- The sample record is **unsigned** (Sourcelume Attest is still a discussion).
- It is a **producer's own claim** — no certification, no adjudication, no
  "approved" flag anywhere.
- `disclosure: complete` is only honest because the sample *knows* its data.
  Realistic partial/undisclosed cases are covered by the spec examples.
- One token = one character (char-level model); `tokens` are per epoch,
  following the Mímir Table-10 convention.
