# QuantumFreight | Intelligent shipment allocation

A local, interactive decision-support application for selecting one of two qualified quotes per shipment while meeting delivery SLAs and preventing double booking of globally exclusive dispatch slots. Includes genuine gate-level Qiskit QAOA code, ideal and noisy Qiskit Aer sampling, an independent exact classical MILP, CSV input and output, business KPIs and a commercial scenario calculator. A functional implementation for a deliberately bounded business model; **not a certified production or quantum-advantage claim**. No real client data or quantum hardware used.

## Run tomorrow — Windows / PowerShell

1. Extract the ZIP into a permitted local folder. Open **the folder containing app.py**, not its parent, in VS Code.
2. Use Python 3.11 (3.12 also suitable; use approved packages and repository on corporate devices). From terminal:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python -m streamlit run app.py
```

If PowerShell policy blocks activation, **do not bypass corporate security**; use the virtual environment executable directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m streamlit run app.py
```

macOS/Linux activation: `source .venv/bin/activate`. Browser URL: http://127.0.0.1:8501. Click **Run optimization**. First run before the meeting; stop with Ctrl+C. Installing packages needs an approved network/package mirror; running does not require cloud credentials, IBM/Azure accounts or QPU access. Streamlit telemetry is disabled. Do not enter real company data or install software without permission.

## Live demo path (5–7 min)

- Keep the sample scenario (six shipments, p=2, 1024 shots, three restarts). Show quotes, SLA, dispatch slots. Explain S01 and S02 both want SWIFT-W1; booking both is impossible. S05/B breaches SLA.
- Run and show business allocation. Read actual QAOA metrics on screen; do not memorize a guessed number. Compare with exact MILP and incumbent. Export CSV.
- Quantum lab: show convergence, measured bitstrings, and decoding. In Qiskit `101010` means business sequence A,B,A,B,A,B (q0 is rightmost).
- Noise & benchmark: compare feasible/optimal shot fractions, wall times; change two-qubit error to 8% for a stress test if time permits. Noise may not monotonically worsen every finite-shot run. Noisy sampling is not hardware execution.
- QUBO/circuit: show gates and coefficients. Explain p, gamma, beta, shots, and penalty. Commercial tab: demonstrate illustrative unit economics.

## Verified sample results

Independent MILP / exhaustive verification (sample synthetic data):

| KPI | Incumbent all A | Exact optimal |
|---|---:|---:|
| Freight USD | 3,890 | 3,150 |
| CO2 kg | 680 | 543 |
| Shipment-days (sum) | 8 | 10 |
| SLA compliance | 100% | 100% |
| Dispatch conflicts | 0 | 0 |
| Weighted objective USD-equivalent | 4,078 | 3,354.30 |

$740 freight savings (19.02%), 137 kg CO2 avoided (20.15%), with 2 more total shipment-days but no missed SLA. 18 of 64 allocations are feasible. The exact optimum is `101010`. The synthetic dataset is designed to show tradeoffs; savings are not evidence of quantum-specific advantage or expected client results.

## Verification status

- Executed in build environment: 8 classical/model tests pass, all 64 QUBO and Ising energies verified; independent NumPy QAOA mathematical simulation executed; Python syntax compile passed.
- **Not executed here**: Qiskit/Aer tests and Streamlit browser runtime. Dependencies were unavailable and package downloads blocked by DNS/network. Quantum test module is skipped when packages are missing; after installation verify `python -m pytest -q` shows all tests pass (11 tests expected). If any skip/failure, resolve before claiming a live run. No precomputed values are substituted into the app.
- `python reference_check.py` is a separate NumPy math cross-check only, not Qiskit execution. Use `python smoke_demo.py` to exercise actual Qiskit/Aer in the terminal before launching the app.

## Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit dashboard, input, run orchestration, charts, exports |
| `model.py` | Validation, business cost, constraints, QUBO, Ising, classical solver, decoding |
| `quantum.py` | Parametric Qiskit circuit, optimizer, Aer noise and sampling |
| `reference_check.py` | Independent mathematical cross-check (never used as app fallback) |
| `smoke_demo.py` | Terminal Qiskit integration run |
| `data/shipments.csv` | Synthetic two-quotes-per-shipment sample |
| `tests/` | Unit and integration tests |
| `docs/DEMO_GUIDE.md` | Hinglish explanation, business pitch, manager questions, research |
| `docs/CODE_WALKTHROUGH.md` | Source line-by-line explanation |
| `docs/VALIDATION.txt` | Executed checks and limitations |
| `docs/EXECUTIVE_DECK.pptx` | Sales/manager presentation |

## Scope & roadmap

Supports 1–10 shipments, exactly two candidate options each, exclusive capacity slots, per-shipment SLA, nonnegative cost/CO2/time weights. No routing sequence, actual distance engine, multi-stop vehicle routing, uncertain transit, supplier quality prediction, customs, dynamic tender API, inventory or multi-unit capacity planning. A and B are options, not globally fixed vendors. Real integration needs quote normalization, qualified-carrier filtering, real booking IDs, access control, audit trail, validation, data governance, production classical solver and independent hardware benchmarking. Read `docs/DEMO_GUIDE.md` for rollout and commercialization. No client deployment or automatic booking.
