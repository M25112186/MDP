# Water Quality AI Module

AI-powered screening report for the **IoT-Enabled Portable Water Quality Screening and Monitoring System**.
This module reads sensor samples (written to Firebase by the ESP32), checks them, compares them with
BIS / WHO reference limits, asks a pretrained LLM to explain the results, and returns a report to the UI.

> Preliminary screening only. It does not replace certified laboratory testing and never says water is "safe".

## 1. Data flow (explain this at the review)

```
Water sample -> sensors -> ESP32 -> Firebase /samples
                                        |  (Admin SDK, or mock_data.json in development)
                               1. validator.py     is each reading present, valid, calibrated, not saturated?
                               2. comparator.py    compare with reference_limits.json (BIS + WHO)  <- no AI
                               3. llm_client.py    pretrained LLM explains the results (JSON in, JSON out)
                               4. report_builder   safety-check the LLM text, add limitations, build report
                                        |  GET /api/report/latest
                               frontend/ai-report.js  -> "AI Water Quality Report" section of the UI
```

Key design ideas:
* **Code decides, AI explains.** Within/outside limits is plain Python, so it is repeatable and testable.
  The LLM only turns the results into plain language. Measurements in the report always come from the sensor record.
* **Three reading qualities:** `ok` (confirmed), `indicative` (uncalibrated / doubtful -> shown as "not confirmed"),
  `unusable` (missing, invalid, saturated, unplugged -> never compared, never sent to the LLM as a number).
* **Never a misleading report:** if no essential sensor (pH, TDS, turbidity) is usable, the LLM is not called and the
  report says screening is not possible. If Firebase is down the API returns an error instead of a report.
  If the LLM fails or its text sounds like a safety verdict, a rule-based explanation is used.
* **Limits live in `backend/reference_limits.json`**, separate from the prompt (`backend/prompts/system_prompt.txt`).

## 2. Folder layout

| Path | Purpose |
|---|---|
| `backend/main.py` | FastAPI app and endpoints |
| `backend/firebase_client.py` | Mock source and Firebase source (same interface) |
| `backend/validator.py` | Missing / invalid / uncalibrated / saturated / suspicious checks |
| `backend/comparator.py` | Reference-limit comparison and overall screening level |
| `backend/reference_limits.json` | BIS IS 10500 + WHO limits with basis and source text |
| `backend/llm_client.py` + `prompts/system_prompt.txt` | LLM API call and rules for the model |
| `backend/report_builder.py` | Builds the report, safety guard, rule-based fallback |
| `frontend/ai-report.js` | Drop-in report section (vanilla JS, no framework) |
| `frontend/ai-report-demo.html` | Standalone page to see the section working |
| `tests/` | 70 automated tests |
| `mock_data.json` | 5 mock Firebase records (kept separate from the real database) |
| `scripts/generate_sample_reports.py` | Writes a report per mock record to `sample_outputs/` |

## 3. Setup

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
```

Edit `.env`. For development with mock data you only need `ANTHROPIC_API_KEY` (or set `LLM_PROVIDER=none`
to run without any API and see rule-based explanations).

## 4. Run

```bash
uvicorn backend.main:app --reload
```
* Demo page: http://localhost:8000/ui/ai-report-demo.html (pick any of the 5 mock samples)
* API docs: http://localhost:8000/docs
* Endpoints: `/api/health`, `/api/samples`, `/api/report/latest`, `/api/report/{sample_id}` (add `?refresh=true` to skip the cache)

## 5. Tests

```bash
pytest -q
```
Covers: all-normal, abnormal pH, high turbidity, high TDS, multiple unusual parameters, missing readings,
uncalibrated pH, disconnected sensor, invalid/impossible input, null timestamp, saturated sensor, Firebase
unavailable, LLM failure, malformed LLM output and unsafe LLM claims. No real network or API key is used
(the LLM is faked, the Anthropic client is tested with `httpx.MockTransport`).

Sample output for every mock record: `sample_outputs/`.

## 6. Switching from mock data to the real device

Only `.env` changes:

1. Firebase console -> Project settings -> **Service accounts** -> *Generate new private key*. Save it as
   `secrets/firebase-service-account.json` (this folder is git-ignored; never commit it).
2. In `.env` set:
   ```
   DATA_SOURCE=firebase
   FIREBASE_DATABASE_URL=https://YOUR-PROJECT-default-rtdb.firebaseio.com   # same as FIREBASE_URL in the ESP32 code
   FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json
   FIREBASE_SAMPLES_PATH=samples
   ```
3. Restart uvicorn. Reports now carry no "SIMULATED" label. The Admin SDK bypasses your database rules, so the
   rules that protect the ESP32 do not need to change.

Remember: Firebase does not store `null`, so an uncalibrated pH simply has no `ph_value` key. The validator treats
a missing key and `null` the same way.

## 7. Adding it to the teammates' UI

1. Copy `frontend/ai-report.js` next to the UI's scripts.
2. Add `<div id="ai-report-root"></div>` where the report should appear, then
   `<script src="ai-report.js"></script>` and
   `<script>AIReport.init({ apiBase: "http://localhost:8000", root: "#ai-report-root", refreshMs: 30000 });</script>`
3. If the UI is served from another address, add it to `CORS_ORIGINS` in `.env`.

The section does not touch any existing element. (The teammates' UI source was not provided, so this has only been
tested in the standalone demo page.)

## 8. What still needs your hardware, credentials or API access

* Real Firebase read (service-account key and database URL).
* Real LLM answers (`ANTHROPIC_API_KEY`); the LLM request/response handling is tested only with mocks.
* The live ESP32 -> Firebase -> report path.
* Verifying `reference_limits.json` against the current BIS IS 10500 and WHO documents (status is marked DRAFT in the file).

## 9. Known limitations (be upfront about these in the review)

* Firmware sends turbidity as whole NTU, so a "1 NTU" reading is right at the BIS acceptable limit and is coarse.
* `tds_ppm` is just EC x 0.5, so TDS and EC are one measurement, not two independent ones.
* The firmware only reports `too_low` for turbidity; a floating pH or TDS pin cannot be reliably detected as "unplugged".
* There is no TDS "calibrated" flag; factor 1.0 is treated as "calibration unknown" (a note, not a downgrade).
* The unsafe-claim filter is a keyword heuristic; it is deliberately conservative and falls back to rule-based text.
