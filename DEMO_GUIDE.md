# QuantumFreight — manager demo & learning notes

## 1. Opening script (45 seconds)

“Today I am demonstrating QuantumFreight, a constrained shipment-allocation solution. A logistics planner receives competing carrier quotes for shipments going to different cities. Selecting the cheapest quote for every shipment independently can lead to double booking or missed delivery SLAs. Our model optimizes the entire batch jointly, considering freight spend, carbon emissions and delivery time, while enforcing shipment-level SLA and dispatch-slot capacity constraints. I translate that business problem into a QUBO and an Ising Hamiltonian, implement QAOA using native Qiskit gates, then decode measured quantum states into a feasible shipment allocation. I benchmark against an independent classical MILP and evaluate sensitivity to simulated hardware errors. Today everything runs locally with no QPU usage. This is an evaluation of quantum optimization, not a claim of quantum advantage.”

## 2. What problem did I solve?

Freight tendering / carrier allocation. A shipment already has an origin, destination and product; two approved quotes are available. A quote is tied to a dispatch slot. A slot is one exclusive bookable capacity reservation — not the entire carrier capacity. If two options use the same slot, they cannot both be selected. Clients use such batch decisions for procurement, capacity allocation, cost-to-serve reduction, SLA adherence, and emissions reporting. The model handles a simplified but realistic operational subproblem; it does not calculate actual routes or book trucks. Input data is synthetic; these are not real carrier quotes.

**Example:** S01 Electronics Pune→Mumbai and S02 Pharma Pune→Ahmedabad share SWIFT-W1 in their B quotes. S01/B saves $200 and S02/B saves $250, but both cannot use the same slot. Choose one globally, considering all objective terms. S05/B is cheaper but takes 3 days versus SLA 2; reject it. S03/S04 compete for ECO-S1. S05/S06 share NORTH-N1. Each shipment is one qubit because it has exactly two choices, not because each city or dollar is a qubit.

## 3. Architecture: full execution flow

| # | What happens | File / tech |
|---|---|---|
| 1 | Load sample or user CSV, quotes with A/B | pandas, app.py, model.py |
| 2 | Validate columns, finite nonnegative values, two options, consistent shipment details | validate() |
| 3 | Compute business score, identify SLA violations and shared-slot conflicts | make_problem() |
| 4 | Encode one binary decision per shipment, build QUBO with penalties | NumPy |
| 5 | Convert x=(1−Z)/2 to Ising coefficients h/J | ising() |
| 6 | Separately solve a direct constrained MILP with 2N binary variables | SciPy/HiGHS |
| 7 | Create parameterized Qiskit QuantumCircuit, initialize H on each qubit | build_ansatz() |
| 8 | Apply cost RZ/RZZ and mixer RX for p layers | Qiskit gates |
| 9 | Compute exact simulated expectation; classical COBYLA searches angles | Statevector, SciPy |
| 10 | Bind trained angles, copy circuit, measure, transpile to rz/sx/x/cx | Qiskit |
| 11 | Sample identical ideal and synthetic-noisy circuits | AerSimulator, NoiseModel |
| 12 | Decode counts, reject infeasible samples, pick lowest weighted score among observed feasible states | outcome(), decode() |
| 13 | Compare business KPIs, shot quality and runtime, export plan | Streamlit, Plotly |

## 4. Mathematics in simple language

### Binary encoding

Six shipments = six binary decision variables and six model qubits. Each bit is 0 for A and 1 for B. There are 2^6=64 possible assignments. The H gate prepares a uniform superposition. Qiskit displays q5 q4 q3 q2 q1 q0, so `101010` is A B A B A B in shipment order. Costs are encoded as Hamiltonian coefficients, NOT loaded as amplitude/angle-encoded data values or QROM. The circuit angles implement phase evolution from those coefficients. H creates superposition; cost phase alone does not change probabilities; RX mixer and interference reshape probabilities. A quantum measurement returns one candidate, not all 64.

### Cost function

For option a of shipment i: c_i(a) = freight_USD + carbon_price_USD_per_tonne × CO2_kg/1000 + day_price_USD_per_shipment_day × delivery_days. Defaults $100/tonne, $15/day are illustrative preferences, not cash outflows. Direct freight savings must be reported separately from weighted score. Shipment-days are summed, not total calendar completion time.

QUBO E(x) = constant + Σ linear_i x_i + Σ quadratic_ij x_i x_j. Start with Σ[c_i(A) + (c_i(B)−c_i(A))x_i]. If B is late, add P x_i; if A late, add P(1−x_i). If two B quotes share a slot, add P x_i x_j. If A/B share a slot, add P(1−x_i)x_j; A/A add P(1−x_i)(1−x_j). Every violation adds P. Exactly one of A/B is enforced by representation, so no extra constraint qubit required. P = 1 + Σ |c_i(B)−c_i(A)|, enough to make any infeasible state more expensive than every feasible state (provided at least one exists). In sample P=$1,253.10. Too-large P makes optimization conditioning harder; scale coefficients before gates. A finite QAOA sample may still be infeasible, so validate it.

Example S01 and S02 both choose B (x0=x1=1) → P × 1 × 1. Choose S01/A S02/B → P × 0 × 1 = 0. For S05/B late add P*x4.

### Ising mapping

Z gate/eigenvalues: |0> corresponds to z=+1, |1> corresponds to z=−1. Substitute x=(1−z)/2. A QUBO term q*x_i*x_j becomes q/4 − q/4*z_i − q/4*z_j + q/4*z_i*z_j. This is why q/4 is added to the constant and coupling J, and subtracted from both linear h coefficients. All 64 sample energies were independently checked. Constant K contributes only a global phase and can be ignored in circuit; scaling by a positive factor preserves argmin. We calculate actual expected USD-equivalent energy for charts.

### Actual QAOA gates

- H: |0> to (|0>+|1>)/√2. Across 6 qubits, each state starts with probability 1/64.
- Cost Hamiltonian H_C = Σ h_i Z_i + Σ J_ij Z_i Z_j. Implement exp(−i γ H_C / scale) using RZ(2γh_i/scale) and RZZ(2γJ_ij/scale). RZZ can create correlations via phase and later mixing.
- Mixer H_B = Σ X_i. RX(2β) implements exp(−i β X_i), moving amplitudes between different assignments.
- p = number of alternating layers. p=2 has four trainable angles. More p increases expressivity and circuit depth, but is not guaranteed to improve finite-budget optimization or noise robustness.
- Gamma and beta are variational angles, not the product prices. COBYLA is a derivative-free classical optimizer; it repeatedly calls the circuit and calculates expectation Σ probability(state) × energy(state). Minimize expected penalized energy, not just probability of optimum. Three restarts reduce local minimum risk, do not guarantee convergence.
- Statevector uses complex amplitudes; probabilities are absolute square. It is exact classical simulation for small n, not quantum execution. No measurement shots are used during training. Real hardware would require estimation via repeated shots / primitives and a much larger budget.
- Shot = one circuit execution and measurement. 1024 shots are 1024 samples. In a simulator this is local computing, not paid hardware shots. Best observed feasible state is chosen, not the most frequent state and not a secretly substituted classical result.
- Transpilation converts high-level gates into a target basis, optimizes and (for real devices) maps to hardware connectivity. Here no hardware topology mapping; basis rz/sx/x/cx. Depth = longest gate dependency path; not total gates or a direct measure of physical time.

## 5. Evidence and what is better

**Classical verified:** all-A $3,890 → exact $3,150 (−$740, −19.02%); CO2 680→543 kg (−20.15%); SLA 100%, conflicts zero; shipment-days 8→10. Both savings come from solving the optimization problem, not necessarily from quantum. Weighted optimum is $3,354.30 versus $4,078 baseline. Six shipments, 64 allocations, 18 feasible. Do not claim the QAOA result until actually observed on the laptop.

**Independent NumPy mathematical check** (same QAOA equations, same default optimizer settings, no Qiskit/Aer): initial uniform feasible probability 28.125%, optimal probability 1.5625%; trained reference ideal feasible probability 92.71%, optimum probability 13.22%. Exact ideal reference not shot counts. Different software versions/optimizer trajectories may change the result. It demonstrates probability concentration relative to uniform random, not runtime advantage over MILP or classical sampling heuristics. In app show actual measured fractions for ideal/noisy, weighted gap vs exact and runtime. Classical MILP is the stronger baseline than brute force or greedy; small MILP likely much faster. QAOA is an approximate candidate generator. Post-selection uses classical feasibility checks. The application enumerates 2^n energies during exact simulator training for transparency; not a scalable production quantum pipeline.

## 6. Noise: what manager wants

The exact statevector/ideal Aer assume error-free gates. The noisy model applies illustrative depolarizing errors to SX/X (1q) and CX (2q) after transpilation; virtual RZ has no noise in this model. Readout flip probability models classical measurement errors. Default 0.2%, 2%, 1% are synthetic probabilities, not calibrated device gate infidelities or actual observed hardware errors. Reuse ideal-trained parameters to isolate inference sensitivity. Increase two-qubit probability to 8% and compare feasible / optimal shot percentages and gap. Finite shots and random seed mean the noisy best observed plan can still match optimum; one run is not statistical proof. More rigorous benchmark: multiple seeds/instances, confidence intervals, varied p/noise, compare strong classical algorithms, include compilation, training and sampling end-to-end.

Physical qubits = hardware elements, logical qubits = error-corrected encoded qubits. No universal ratio: overhead depends on physical error rates, target logical error, code distance, architecture and algorithms. Our six simulated **model qubits** are not six fault-tolerant logical hardware qubits. Do not claim 100 physical = 20 logical. Hardware-specific calibration, connectivity, error correction, fault-tolerant resource estimates and authorization are future work. No real hardware run, no bill, no guarantees.

## 7. Client-facing business & billability

Pitch: “We help logistics procurement teams improve cost-to-serve and dispatch capacity utilization with auditable, constraint-aware allocation. We provide a classical production path and an optional quantum-readiness evaluation, with transparent benchmarks and risk controls.”

| Engagement | Deliverable | Illustrative billing structure |
|---|---|---|
| Discovery | Assess TMS/ERP, quotes, historical allocation, SLA and dispatch resources | Fixed fee / consulting effort |
| Paid benchmark | Compare existing planner vs MILP vs QAOA on approved historical cases; reproducible KPI report | Fixed fee milestones |
| Implementation | Data connectors, approved service, orchestration, validation, UAT and audit | Milestone-based engineering |
| Managed optimization | Scheduled classical solve, SLA monitoring, exception workflow, dashboards | Monthly service / per-batch tier |
| Quantum R&D | Larger benchmark, hardware feasibility and vendor cost estimate | Separately scoped and authorized time/materials |

Illustrative calculator: if every comparable batch saves $740, 100 batches/month gives $74,000 gross freight scenario savings. If service fee assumption is $2,000/month then $72,000 after this fee only, not total net profit, excludes implementation, cloud, tax, disruption and other costs. No actual client price or savings guarantee. Historical validation, baseline agreement, business adoption, solver costs, deployment costs and legal/procurement approval are required. A client should buy business outcomes first, not “quantum” branding alone.

## 8. Anticipated questions — concise answers

**Why QAOA instead of Grover?** Grover is for oracle-based unstructured search, with quadratic query reduction under assumptions; encoding cost matters. Here we minimize a weighted combinatorial objective with shared constraints, so QAOA maps naturally to Ising. Grover optimization variants exist but need threshold/oracle circuits. No generic quantum speedup from QAOA.

**How is this different from the supplier discovery demo?** That demo uses search/filter criteria and alternative encodings. Our business outcome is selecting a portfolio of quotes simultaneously, with interactions between choices. We use basis decision variables and a cost Hamiltonian, not angle encoding of raw prices.

**Why six qubits, not twelve?** Two choices allow one bit per shipment. If each shipment has K choices, one-hot encoding uses K variables per shipment with exactly-one penalties; compact encoding uses ceil(log2 K) bits but can introduce invalid encodings and higher-order terms. Real capacity constraints may require slack variables / additional qubits. No automatic scalability claim.

**Why not use classical?** For this small case use classical MILP in production. Quantum evaluation is a research option for future constrained optimization, not a replacement today. We compare exact solution quality, runtime and robustness so the decision is evidence-based.

**Why do I need an exact benchmark?** It provides the true optimal weighted score and confirms feasibility independently. It is not used to fit QAOA parameters or replace missing quantum samples.

**What is the objective gap?** Quantum observed feasible weighted score minus exact feasible optimum. Zero means matched for that instance, not quantum advantage. We also report direct freight cost separately because optimizing a weighted objective does not always minimize freight alone.

**What if no feasible state is sampled?** We say no quantum recommendation. Exact MILP remains separately available. If even MILP is infeasible, revise constraints and don't produce a plan.

**How does performance scale?** 2^n statevector amplitudes; our code caps at ten. 20 qubits ~1,048,576 amplitudes, 30 ~1 billion (~16 GB for complex128 amplitudes alone). Actual hardware doesn't store a classical statevector but requires gate/shot resources and error management. Large-scale classical optimization and decomposition are needed.

**What is the noise test?** Same bound circuit and seed, ideal vs synthetic depolarizing/readout model. Not a particular device or error-corrected experiment. More realistic study uses backend-specific calibration and connectivity.

**Can we run in Azure Quantum?** This release uses local Qiskit Aer only. Future hardware provider integration depends on supported target/SDK, availability, calibration, security and approved budget. Don't claim Azure deployment or hardware access.

**How do you integrate real business data?** Import qualified quotes from TMS/ERP/API, map real dispatch resource IDs, normalize currency, unit, delivery and carbon methodology, validate, solve, send approved recommendation back to planner. Human approval before booking. Production needs authentication, RBAC, audit, monitoring, security testing, backups, integration, change control, reliable classical fallback and performance SLAs.

**What is your research contribution?** Applied implementation and transparent benchmark for a bounded shipment tender problem, not a new quantum algorithm or original peer-reviewed research. We follow QAOA literature; no claim of novel proof.

## 9. Research and references

- Farhi, Goldstone, Gutmann (2014), *A Quantum Approximate Optimization Algorithm*, https://arxiv.org/abs/1411.4028 — core alternating cost/mixer approach.
- IBM Quantum, *Quantum approximate optimization algorithm*, https://qiskit.qotlabs.org/docs/tutorials/quantum-approximate-optimization-algorithm — Qiskit Hamiltonian/ansatz workflow. Hardware portions are deliberately not used.
- IBM Quantum, *Utility-scale QAOA*, https://qiskit.qotlabs.org/learning/courses/quantum-computing-in-practice/utility-scale-qaoa — QUBO to Ising conversion and quantum optimization workflow.
- IBM Quantum, *Build noise models*, https://quantum.cloud.ibm.com/docs/en/qiskit/build-noise-models — depolarizing and readout models for Aer.
- Qiskit Aer simulator API, https://qiskit.github.io/qiskit-aer/stubs/qiskit_aer.AerSimulator.html — local sampling interface.
- All logistics data and commercial assumptions are illustrative and created for this app. No colleague code/images were provided in this turn; design is based on the two pasted transcripts, not their source code.

## 10. Learn in order tonight

1. Read README and understand the dataset. Open model.py lines 64–102 for QUBO and Ising. Recalculate one conflict manually.
2. Read quantum.py lines 13–26 (circuit) and 29–49 (optimizer), then 52–66 (noise). Be able to explain each line.
3. Run tests and smoke_demo.py on an approved laptop; then run Streamlit and rehearse with the default scenario. Never claim an unexecuted run.
4. Read slides and practice the opening script. End with classical comparison and hardware limitation. If asked to prove better runtime, be direct: no demonstrated advantage.
