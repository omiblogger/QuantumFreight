# QuantumFreight — Live demo playbook

**Audience:** Chandra and the internal quantum team | **Maximum:** 15 minutes | **Speech:** simple professional English | **Private preparation:** Hinglish. Based on the two manager conversations, the original QuantumFreight source ZIP and the laptop dashboard screenshots. Use this as a speaker's guide, not a document to screen-share. The speech is a suggested script; don't read the backstage notes aloud.

## 1. What the manager actually wants

The feedback is clear: your business side is strong; add enough gate-level and algorithm-level explanation that the audience knows WHY each step exists. Tell one connected story, not five independent tabs. Show Qiskit code instead of deriving equations on a slide. Explain the inputs, outputs, why QAOA, entanglement, shots, evidence, limitations, scaling and next action. Do not borrow the other demo's Grover, 11 qubits, 10 shots, or the second transcript's 7-qubit similarity/kernel circuit: those are different implementations.

**Central message:** QuantumFreight is a simulator-based hybrid quantum–classical PoC for jointly allocating freight shipments under cost, emission, transit-time, SLA and slot-capacity requirements. QAOA produced the same optimum as independent MILP on the demonstrated small instance; we measured sensitivity to noise. The future work is circuit and problem optimization plus rigorous benchmarking, not waiting for hardware alone.

### The whole algorithm in one paragraph — remember this

> We start with shipment quotes and convert each shipment's A-or-B choice into one binary variable. We create a weighted cost function and add penalties for late deliveries and overlapping dispatch slots, so invalid choices are unattractive. We translate that model into a quantum cost Hamiltonian, initialize the qubits in a uniform superposition, and apply alternating cost-phase and mixer gates to shape the probability distribution. A classical COBYLA optimizer adjusts the circuit angles to reduce the expected cost. Once trained, we measure the circuit repeatedly using Qiskit Aer, decode the bitstrings into actual carrier choices, discard invalid allocations and select the lowest-cost feasible measured plan. An independent classical MILP establishes the exact benchmark, and an ideal-versus-noisy comparison tells us how sensitive the quantum sampling is to errors.

**Hinglish memory:** Data → choice → score/rules → QUBO → Ising → superposition → phase + mixing → COBYLA → shots → decode/filter → compare → business result.

## 2. Arrange screens before the call

- Open your existing deck, Streamlit browser and VS Code. Use whole-screen sharing only if allowed; close private windows. Set browser zoom to a readable level; code font 16–18. Hide terminal after starting app, hide unrelated tabs and Explorer clutter. Do not delete working source.
- In VS Code, pin `data/shipments.csv`, `model.py`, `quantum.py`, `app.py`. Keep line numbers enabled. Use `Ctrl+G` for the line numbers below (original ZIP version), `Ctrl+F` for function names if your local version differs. Collapse long functions not being discussed.
- Start from project root: `python -m streamlit run app.py`. Before meeting run `python -m pytest -q` and `python smoke_demo.py`. Original package passed 8 model tests; quantum test module was skipped in the build environment. Laptop screenshots demonstrate working dashboard, but the complete local pytest result was not supplied. Only say 11 tests passed if you actually see that result.
- Pre-run default scenario and keep screenshots as backup. To demonstrate live, click **Run optimization** once. A changed control invalidates the saved result until you run again. Never present old results as the output of changed settings.
- Default data is synthetic; do not upload confidential company/client data to external services. No real QPU, Azure Quantum, cloud API, SAP integration, or quantum hardware charges in this version.

### Timing / screen-switch order

| Time | Screen | Goal |
|---|---|---|
| 0:00–1:20 | Deck slides 1–2 | Business challenge, real example and objectives |
| 1:20–3:00 | App top + sidebar | Inputs, encoding, controls, run |
| 3:00–6:30 | VS Code: model.py → quantum.py | Actual algorithm; why each technical step |
| 6:30–8:10 | App: QUBO / circuit → Quantum lab | Gates, trained angles, convergence, sampling |
| 8:10–10:10 | App: Business decision | Allocation, tables, freight and carbon graphs |
| 10:10–11:30 | App: Noise & benchmark | Feasibility, optimality, noise, timings |
| 11:30–12:15 | App: shots change (if asked/time) | 256 versus 1024 or 4096; rerun |
| 12:15–13:15 | Commercial value + closing | Future work and client value |
| 13:15–15:00 | Buffer / questions | Hard stop at 15 minutes |

If time is short, skip slide 2 detail, optional shots rerun and commercial fee example, but keep at least the main circuit code and noise chart. Manager said not to explain all math; never spend three minutes on a formula.

## 3. Exact live speaking script (English) + where to point

### A. Opening and business problem — deck (0:00–1:20)

**Show:** slide 1, then slide 2. Point to shared slot and SLA example.

**Say:**

“Good afternoon, everyone. My use case is QuantumFreight, a hybrid quantum–classical shipment allocation solution. The business problem is that a logistics team has several shipments and multiple carrier quotes. Selecting the cheapest quote for each shipment independently can create delivery delays or capacity conflicts. For example, two shipments from Pune have cheaper offers from Swift Logistics, but both require the same dispatch slot. We cannot book both. So instead of making independent decisions, I am optimizing the shipment allocation as a whole. The goal is to reduce freight cost and carbon emissions while considering transit time and respecting delivery commitments and dispatch capacity.

For this proof of concept, I have implemented QAOA in Qiskit and compared its output with an independent exact classical optimizer. I have also included a noise simulation to understand how the quantum result behaves under errors. Let me show the input and then walk through how the algorithm converts it into a business decision.”

**Why this opening:** Pehle business pain, phir algorithm. Not a quantum physics lecture. Current system is a carrier-quote allocation model, not route sequencing or full vehicle routing.

### B. App input and controls (1:20–3:00)

**Show:** switch to browser. Top metrics and expanded **Input: vendor quotes, commitments and dispatch slots**. Point to S01/S02 `SWIFT-W1` and S05 B `days=3`, `sla_days=2`. Scroll sidebar.

**Say:**

“Here we have six shipments and twelve carrier quotes, with exactly two options per shipment. The input contains the product, origin, destination, delivery commitment, vendor, dispatch slot, freight cost, transit days and carbon emissions. We can upload another CSV of the same format.

Each shipment is one binary decision: zero selects option A and one selects option B. That is why we use six model qubits rather than twelve. Six binary choices give us 64 possible allocations, but only 18 satisfy the SLA and slot-capacity constraints. This count is calculated classically in our small PoC.

On the left, carbon price and time weight let the business decide how strongly emissions and delivery time should influence the cost. The SLA and capacity rules remain hard business requirements. The quantum controls are the number of QAOA layers, number of measurements, optimizer restarts and evaluation budget. I am using two layers and 1,024 shots per experiment. The noise controls represent synthetic single-qubit, two-qubit and readout errors. I will run the optimization with these settings.”

**Click:** `Run optimization`. Let it finish. If no result, show error honestly and use prior screenshots as recorded evidence. Briefly say that the program runs MILP, trains QAOA, then samples ideal and noisy circuits. Do not claim instant production processing.

### C. Code: business model → Qiskit (3:00–6:30)

**Switch:** VS Code `model.py` line 64, scroll to 75–86. No need to show the whole file.

“Now the question is how we convert this business problem into a quantum circuit. In this function, I calculate the weighted score for both carrier options. I also identify delivery SLA violations and shared-slot conflicts. We add a sufficiently large penalty for those violations. This gives us a QUBO, which is a binary optimization model with individual decision costs and interactions between pairs of decisions.”

**Point:** `scores`, `late`, `conflicts`, `penalty`, `quadratic`. At line 75 the default penalty is $1,253.10. It is a mathematical penalty, not a fee the customer pays. It exceeds the full possible raw score range, so an infeasible allocation cannot beat any feasible allocation if one exists.

**Jump:** `model.py` line 97 (`ising`).

“The next step is translating this binary cost model into the Ising form, which allows us to represent the individual costs and pairwise interactions using quantum Z and ZZ operators. This gives us the cost Hamiltonian that the quantum algorithm will optimize.”

**Switch:** `quantum.py` line 13. Point at 17–25. This is the main technical section.

“Here I am building the actual Qiskit circuit, rather than using a black-box quantum optimizer. We create six qubits and first apply Hadamard gates. This prepares a uniform superposition, meaning all 64 candidate bitstrings initially have equal measurement probability. It does not mean we can read all the answers at once.

Next, the RZ gates encode the individual cost contributions into the relative phases of the quantum state. The RZZ gates encode the interactions between two shipment decisions. We need these interactions because, for example, the two Pune shipments cannot independently choose the same dispatch slot. These gates can create entanglement, which lets the quantum circuit represent correlated choices rather than treating every shipment independently. The cost gates alone only change phases, so next we apply RX mixer gates. They allow amplitudes to interfere and redistribute, changing which allocations are likely to be measured.

We repeat this cost-and-mixer sequence twice. Gamma controls the strength of the cost phase and beta controls the mixing. With two layers we train four parameters.”

**Jump:** `quantum.py` line 29, point at 39–46.

“Those parameters are not fixed manually. In this training function, a classical optimizer called COBYLA proposes angles. Qiskit Statevector simulates the resulting quantum state and gives us the exact probabilities. We calculate the expected penalized cost and feed it back to COBYLA, which updates the angles to reduce that cost. This is why it is a hybrid quantum–classical algorithm. In our run we used three restarts with up to eighty objective evaluations each.”

**Jump:** `quantum.py` line 52, point at 56–65; then `model.py` line 145.

“After training, we fix the angles, add measurement gates and transpile the circuit into backend-compatible gates. AerSimulator runs it repeatedly to collect bitstrings. We do this once ideally and once with synthetic noise using the same trained circuit. Finally, this function validates measured allocations and selects the lowest-cost feasible state that actually appeared in the samples. It does not replace a missing quantum result with the classical answer. The classical optimizer is an independent benchmark.”

**Transition:** “Now that we have seen how the circuit is built and trained, let me show you the circuit and the measurements in the application.”

### D. Circuit and quantum charts (6:30–8:10)

**Switch:** browser, click **QUBO / circuit**. Scroll past the equations to coefficient tables, Gamma/Beta table, actual circuit and gate counts.

“Here we can inspect the model coefficients and the trained gamma and beta values. The circuit has six horizontal qubit wires. Reading from left to right, we initialize with H, apply the RZ and RZZ cost operations, and then apply RX mixing. That sequence repeats twice. The application also reports transpiled gate counts, including two-qubit CX gates. These counts and the compiled depth help us estimate the circuit's resource requirements.”

**Click:** **Quantum lab**. Point to `Training evaluations`, `Training wall time`, `Compiled circuit depth`. Scroll to **Expected penalized objective (USD-equivalent)** and **Top 16 measured bitstrings**.

“On this graph, the x-axis is the objective evaluation number and the y-axis is the expected penalized cost. The second line records the best value seen so far. The temporary increases can come from optimizer trial steps or a new restart; the best-so-far curve is the useful indicator of progress. In the earlier run we had 240 evaluations, around 0.948 seconds of training time and a compiled circuit depth of 20. These are local simulator measurements, not hardware performance.

The next histogram shows measured six-bit allocations on the x-axis and how often each appears on the y-axis. The two series are the ideal and noisy simulations. It displays the sixteen most frequently observed states combined. A frequent result is not automatically the best result; we check feasibility and choose the lowest weighted-cost measured state. Here the exact optimum is 101010 in Qiskit's displayed bit order. Reading from the rightmost bit for shipment one gives A, B, A, B, A, B.”

**Point:** table below histogram. It is the **exact** benchmark mapping, not a separately labeled QAOA result; the actual quantum plan is in Business decision. Don't claim those two are always identical.

### E. Business output (8:10–10:10)

**Click:** **Business decision**. Point to top four metrics and the recommended allocation table.

“Now we translate the measured bitstring back into something a business user can act on. The ideal QAOA recommendation is the list of selected carrier quotes, with the actual destinations, costs, dispatch slots and delivery days. On this run, the recommended plan costs $3,150, meets all delivery commitments, and produces 543 kilograms of carbon emissions. The weighted gap against the exact classical optimum is zero.”

**Point:** `Freight allocation by destination` chart.

“This chart breaks the selected freight spend down by destination. The x-axis represents the destinations, the y-axis is the selected freight cost in dollars, and the colors identify the selected vendor. A high bar here means a higher cost for that destination, not a higher probability. The business can export the selected rows as a CSV.”

**Scroll:** `Independent exact plan`, comparison table, `Direct freight cost comparison` and `Carbon emissions comparison`.

“This is the independent exact MILP allocation. Below it we compare the all-A incumbent, exact classical MILP, ideal QAOA and noisy QAOA. The incumbent costs $3,890, while all three optimized outputs in this run cost $3,150. That's $740 or roughly 19% less freight spend. Carbon goes from 680 to 543 kilograms, around a 20% reduction. All optimized shipments remain within SLA with no slot conflicts, although total shipment-days increase from eight to ten. So this is a business trade-off, not an improvement on every metric. The quantum implementation matches the classical optimum here; I am not claiming quantum-specific savings or speedup.”

### F. Noise, quality and scalability (10:10–11:30)

**Click:** **Noise & benchmark**. Point to feasibility/optimal table and chart; then timing table.

“Here we evaluate how frequently the circuit produces valid and optimal allocations. Uniform random sampling would give a feasible plan with 28.13% probability and the exact optimum with 1.56% probability. On the recorded 1,024-shot run, ideal QAOA produced about 93.26% feasible and 11.23% optimal measurements. With synthetic errors this dropped to about 83.01% feasible and 10.25% optimal. Even though the best observed answer remained the same, the sampling quality fell. That distinction is important for hardware readiness.

The runtime table separates exact MILP, statevector training, ideal sampling and noisy sampling. For such a small problem, classical optimization is the more practical approach. The objective of this PoC is to understand the quantum encoding, solution quality and noise sensitivity, and establish a baseline for larger experiments.”

**Optional shots experiment (11:30–12:15):** change `Shots per experiment` from 1024 to 256; click Run optimization; wait; inspect same histogram and rates. If enough time, restore 1024 and run again, or use pre-recorded comparisons. Do not promise exact same histogram. The application reruns the training as well because shots are part of the scenario key; for a scientifically cleaner fixed-angle experiment use section 7. Original app does not expose 10 or 1000 exactly.

### G. Commercial relevance and future — close (12:15–13:15)

**Click:** **Commercial value**, show scenario only if time. Switch to final deck slide if desired.

“From a business standpoint, this gives us a potential decision-support use case for logistics or ERP/TMS shipment tendering. If one hundred identical batches each delivered the same $740 savings, that would represent $74,000 in gross monthly scenario savings. After an illustrative $2,000 monthly fee, the scenario is $72,000 before other costs. This is an assumption, not a customer commitment or a quantum-specific benefit.

The next step is to move from this synthetic instance to larger, more realistic allocation problems. I would first reduce the problem size through classical preprocessing, exploit independent groups of shipments and optimize circuit depth and two-qubit gate usage. Then I would compare QAOA with strong classical baselines at multiple problem sizes and noise levels, before deciding which cases are worth testing on hardware. The current model uses six qubits, and the application supports up to ten shipments. I would not scale by simply adding one qubit for every supplier across an enterprise.

So the outcome is an end-to-end simulator-based quantum optimization workflow, with an actionable allocation, an independent classical benchmark and measurable noise sensitivity. Thank you.”

## 4. App navigation — every input, output and chart

Source: original `app.py`. These are actual control labels. The values are defaults or the earlier laptop run; live values can vary.

### Sidebar and top (app.py 16–49)

| UI | Default/range | Meaning / why |
|---|---|---|
| Upload shipment options (CSV) | default local CSV | Change scenario, must have exactly A and B per shipment, 1–10 shipments |
| Download CSV template | button | Export expected format, including the default sample |
| Carbon price ($/tonne CO₂) | 100; 0–10000 | Converts kg emissions into weighted USD-equivalent score; not actual carbon billing |
| Time weight ($/shipment-day) | 15; 0–10000 | Penalizes longer transit softly; SLA remains hard |
| QAOA layers (p) | 2; 1–4 | Number of alternating cost/mixer layers; 2p angles |
| Shots per experiment | 1024; 256,512,1024,2048,4096 | Repeated final measurements, separately for ideal and noisy |
| Optimizer restarts | 3; 1–5 | Different initial angle guesses to reduce local-minimum risk |
| Max objective evaluations / restart | 80; 20–200 step 20 | COBYLA evaluation budget, not measurement shots |
| Random seed | 42 | Controls seeded random initial angles, transpiler and simulator; reproducibility subject to versions/backend |
| 1-qubit depolarizing probability (%) | 0.2; 0–10 | Synthetic error channel on SX/X gates |
| 2-qubit depolarizing probability (%) | 2; 0–20 | Synthetic CX error channel |
| Readout flip probability (%) | 1; 0–20 | Symmetric classical measurement-bit flip |
| Run optimization | button | Exact MILP → QAOA train → ideal Aer → noisy Aer → results |
| Top four KPIs | 6 / 12 / 64 / 18 | Shipments/model qubits, quotes, candidate plans, feasible plans |
| Expanded input table | 12 rows | shipment ID, product, origin, destination, SLA, A/B, vendor, slot, cost, days, CO₂ |

Input slider changes do not automatically calculate new results. Click Run again. If all-A baseline invalid, savings is unavailable; if no feasible assignment exists, optimization stops. If ideal QAOA produces no feasible shot, there is no quantum recommendation; MILP is still independently computed if feasible.

### Tab 1 — Business decision (82–101)

| Display | Meaning | What to say / locate |
|---|---|---|
| Recommended observed quantum allocation | Best feasible ideal-QAOA measured state | Point to $3,150, 100% SLA, 543 kg, $0 weighted gap |
| Allocation table | Six chosen quote rows | Show actual carrier/slot; export observed quantum plan |
| Freight allocation by destination | X destination, Y cost_usd, color vendor | Cost breakdown; hover product/shipment ID |
| Independent exact plan | SciPy MILP, same objective, hard constraints | Compare carrier choices, export exact plan |
| Comparison table | Four methods; freight, CO₂, days, SLA, slot conflicts, weighted score, score gap, freight savings | Best observed vs exact vs incumbent, not an isolated quantum advantage |
| Direct freight cost comparison | X method, Y dollars, color method | All A $3890 vs three $3150 bars in recorded run |
| Carbon emissions comparison | X method, Y kg, color method | All A 680 vs three 543 bars in recorded run |

### Tab 2 — Quantum lab (102–115)

| Display | Meaning |
|---|---|
| Hybrid optimization pipeline | H → RZ/RZZ → RX → COBYLA → measurement → decode → validate |
| Training evaluations | 240 observed (three restarts × up to 80); not shots |
| Training wall time | 0.948 s observed; can change; only train() |
| Compiled circuit depth | 20 observed; longest sequential dependency depth, not gate count or milliseconds |
| Expected penalized objective | X evaluation number; Y expected penalized cost, both raw objective and best-so-far; can jump on exploratory evaluations/restarts |
| Top 16 measured bitstrings | X state, Y count, ideal/noisy grouped bars; top 16 by combined counts; hover feasibility; not all 64 necessarily shown |
| Exact optimal bitstring & qubit mapping | 101010 / 42 decimal, q0 rightmost, table shows exact benchmark option by shipment |

### Tab 3 — Noise & benchmark (116–125)

| Display | Meaning |
|---|---|
| Uniform random (theory) | 18/64 feasible; 1/64 globally optimal (unique optimum in default case) |
| Ideal/Noisy QAOA | Measured feasible and globally optimal percentages, divided by all shots including invalid ones |
| Grouped bar graph | X method, Y percentage, two metrics; not freight savings or accuracy on client data |
| Runtime table | Separate MILP, training, ideal transpilation + sampling, noisy transpilation + sampling times |
| Footer | 1024 shots each; exact probabilities used in training; no speedup claim |

### Tab 4 — QUBO / circuit (126–138)

| Display | Meaning |
|---|---|
| Formula block | Skip verbally; binary decision, weighted cost, penalties, Ising translation |
| Penalty / offset / scale | $1253.10 / $5018.325 / 858.525 underlying defaults; UI formats two decimals; offset common to all states, scale normalizes coefficients |
| Linear coefficients table | One local term per qubit; reflects costs and penalties |
| Quadratic coefficient table | Three shared-slot pairs q0–q1, q2–q3, q4–q5; pairwise interaction, not all-to-all |
| Gamma/Beta table | One angle pair per layer, optimized values, not universal constants |
| Text circuit | Bound circuit drawn before measurement/transpilation; six wires; actual angles |
| Transpiled gate counts | Compiled basis operations, including CX, SX, RZ, X as used plus measurement/barrier as reported; read actual live count rather than guessing |

### Tab 5 — Commercial value (139–149)

Comparable batches/month = 100 default; illustrative monthly service fee = $2,000. Gross = freight savings × comparable batches; net scenario = gross − fee. Benchmark comparison downloadable. No guaranteed savings; excludes implementation, taxes and other costs. Business model: discovery → paid benchmark pilot → integration/managed service, with classical fallback and quantum as evaluation workstream.

## 5. Code to keep on screen, code to skip

**Do not remove source code.** The manager asked to hide mathematical detail in the explanation, not to delete implementation. Use a clean editor layout and these exact jumps. Original source paths and line numbers verified against ZIP.

| Order | File + lines | Point at / why | Show time |
|---|---|---|---|
| 1 | `model.py` 64–86 | weighted score, late, conflicts, penalty, quadratic terms | 35s |
| 2 | `model.py` 97–102 | `ising()` converts QUBO to h/J | 20s |
| 3 | `quantum.py` 13–26 | native Qiskit circuit; H, RZ, RZZ, RX, gamma/beta | 60s |
| 4 | `quantum.py` 29–49 | Statevector, expectation, COBYLA, restarts, bind best | 45s |
| 5 | `quantum.py` 52–66 | measure, transpile, noise channels, Aer run/get_counts | 30s |
| 6 | `model.py` 145–152 | filter measured feasible, lowest score, optimal hit rate | 15s |
| Backup | `model.py` 123–137 | independent MILP, exactly-one, slot capacity, late bounds | if asked |
| Backup | `app.py` 51–68 | wiring/order of MILP, QAOA, ideal/noisy and outcomes | if asked |
| Backup | `model.py` 87–94, 109–120 | explicit state enumeration and decode/KPIs | if asked about scaling |

### Actual core quantum circuit (memorize WHY, not syntax)

```python
# quantum.py 15–26 (excerpt)
offset,h,J=ising(problem)
scale=max(1.0,float(np.max(np.abs(h))),max((abs(v) for v in J.values()),default=0.0))
theta=ParameterVector('theta',2*layers)
qc=QuantumCircuit(problem.n,name='QAOA'); qc.h(range(problem.n))
for layer in range(layers):
    gamma,beta=theta[2*layer],theta[2*layer+1]
    for i,v in enumerate(h):
        if abs(v)>1e-12: qc.rz(2*v/scale*gamma,i)
    for (i,j),v in J.items():
        if abs(v)>1e-12: qc.rzz(2*v/scale*gamma,i,j)
    for i in range(problem.n): qc.rx(2*beta,i)
```

- `ising`: business cost ko Z/ZZ coefficients mein convert. `scale`: normalized numbers for parameter conditioning. `theta`: symbolic angles; `2*layers` because gamma/beta per layer.
- `QuantumCircuit(problem.n)`: 6 independent A/B decisions. `H`: initial equal superposition of 64 basis states. Measurement now would be uniform random, not a solution.
- `RZ`: individual cost contribution changes relative phase. `RZZ`: pair cost (shared dispatch slot) depends on joint state; it can entangle a superposition. It does not by itself change the basis-state probabilities or make every input entangled. `RX`: converts phases into changed amplitude distribution through mixing/interference. No gate alone guarantees that low-cost states become more frequent; training seeks this outcome.
- `2` in rotation angles: Qiskit rotation definitions use half angle in the exponent; factor aligns with cost/mixer evolution. Angles in radians.
- The default input has six nonzero linear Ising terms and three pair terms. Before transpiling, p=2 yields 6 H + 12 RZ + 6 RZZ + 12 RX = 36 logical gate applications (excluding later measurements). This follows from the model and code; it is not the observed transpiled count. RZZ commonly decomposes into CX–RZ–CX; optimized counts depend on compiler and backend. A real device with limited connectivity can require routing/SWAPs.

### Actual hybrid optimization (why statevector?)

```python
# quantum.py 39–46 (selected lines)
circuit=qc.assign_parameters(dict(zip(theta,x)))
probs=Statevector.from_instruction(circuit).probabilities()
expectation=float(probs@values)
# objective logs the cost and retains best angle vector
minimize(objective,initial,method='COBYLA',options={
    'maxiter':maxiter,'rhobeg':0.5,'tol':1e-4})
```

Statevector is a classical mathematical simulation of the full quantum state; it returns all 64 exact probabilities for the current angles. Weighted sum = expected penalized cost. COBYLA is a derivative-free classical optimizer; it probes angle values, updates based on evaluated objective, and can get stuck, so restart. The final circuit is bound to the best evaluated vector. Classical training uses explicit energies for all states. No quantum shots used during this exact training. A more scalable hardware-oriented implementation estimates expectation from measured operator terms or samples; this still has measurement and optimization overhead.

### Actual sampling and selection

```python
# quantum.py 56–65 (excerpt)
measured=circuit.copy(); measured.measure_all()
basis=['rz','sx','x','cx']
compiled=transpile(measured,basis_gates=basis,optimization_level=1,seed_transpiler=seed)
# AerSimulator with noise model if error rates nonzero
result=backend.run(compiled,shots=shots,seed_simulator=seed).result()
# result.get_counts() yields bitstring -> count
```

```python
# model.py 147–150 (excerpt)
indices={int(k.replace(' ',''),2):int(v) for k,v in counts.items()}
valid=[k for k in indices if p.feasible[k]]
best=min(valid,key=lambda k:(p.energies[k],-indices[k],k)) if valid else None
```

The best selection is classical postprocessing over observed states: energy first, frequency as tie-break, then integer index. The known MILP optimum is used to count optimum hits and compute score gap, not to pick the quantum plan or train its angles. `app.py` executes MILP first as a feasibility guard and benchmark, but `train(problem,...)` does not receive `opt`. No feasible measured state → None, not fake recommendation.

**Skip during live demo:** imports, dataclass, validation internals, array shapes, Streamlit CSS/layout, plotting code, session-state hash, tests, README, long LaTeX derivations, optimizer internal mathematics. Keep them intact and ready for follow-ups. Never edit code just to make a live demo appear quantum.

## 6. Expected questions from manager / Chandra — answer in English

Learn the first 12 before the demo. These are likely questions based on the transcripts, not predictions of what they will definitely ask. The short answer is the part to say; add the backup explanation only if asked.

### 1. How many qubits have you used, and why six?
“Six model qubits. There are six shipments and each shipment has exactly two possible quotes, so one qubit represents each A-or-B decision. The state space has 64 allocations. It is not one qubit per vendor or one qubit per CSV row.”

### 2. How will it scale to a global SAP enterprise with thousands of suppliers and constraints?
“I would not map the entire supplier database directly into a single circuit. First, I would use classical filtering, remove dominated quotes where safe, group independent or weakly connected shipments, and create bounded subproblems. Then I would benchmark a quantum optimizer only on difficult coupled allocation decisions. The current PoC explicitly enumerates states and has a ten-shipment cap, so a larger implementation would need a sparse objective, a different evaluation strategy and a scalable constraint encoding.”

Backup: multiple quotes can use one-hot encoding (m binary variables for m choices, exactly-one constraint) or compact binary encoding (ceil(log2 m) bits per shipment, invalid encodings and potentially higher-order interactions). Neither is currently implemented. Partitioning loses global optimality guarantees if shared constraints span groups unless coordinated. Pre-filtering must preserve feasible alternatives; never eliminate options solely because they are individually expensive.

### 3. Why QAOA, not Grover or both?
“Grover is primarily an amplitude-amplification method for finding states marked by an oracle. My problem is not simply finding an eligible supplier; it is minimizing a weighted cost across interacting shipment decisions. QAOA lets me express that directly as a cost Hamiltonian. A separate Grover stage is not necessary in this PoC. Combining them would require an explicit oracle and evidence that preprocessing preserves the global optimum and improves total resources.”

Backup: standard Grover does not inherently return a ranked top ten by cost. A threshold oracle or minimum-finding procedure could be designed, but it has additional oracle construction and search costs. QAOA can search the modeled space for low-cost solutions, but does not guarantee a ranked top-k or exact optimum. My hybrid implementation refers to **quantum circuit + classical parameter optimizer**, not two quantum algorithms. Do not criticize colleague's implementation without inspecting her source.

### 4. Why entanglement? What advantage does it give here?
“Two shipments can compete for the same dispatch slot, so their decisions are correlated. The RZZ gate represents the joint cost interaction in the Hamiltonian and can entangle the qubits during the evolution. That lets the quantum circuit represent dependencies between choices. It is useful for encoding our coupled objective; it is not by itself evidence of quantum advantage.”

Backup: a circuit with only independent single-qubit gates starting from a product state cannot create entanglement. For this data, the interacting pairs are q0–q1, q2–q3 and q4–q5, not all 15 possible pairs. RZZ is diagonal in the measurement basis; it changes phases conditioned on joint state. Mixing then affects the measured probability distribution. The default graph has three disconnected pairs, making it classically easy; this is precisely why it is a small demonstrator, not a quantum-hard instance. We did not measure entanglement entropy or prove entanglement necessary for the optimum.

### 5. How many shots and iterations did you run?
“1,024 shots for the ideal experiment and another 1,024 for the noisy experiment. During training, I used three optimizer restarts with a maximum of eighty objective evaluations each, giving 240 evaluations in the recorded run. Training uses exact statevector probabilities, not shots. These are distinct quantities.”

### 6. What happens if shots increase from 10 to 1,000 or more? Same supplier?
“More shots generally give a more stable estimate of the underlying probability distribution and increase the chance of observing a rare good allocation. They do not change the already-trained circuit or guarantee the same counts or the same best observed answer. If a low-shot run misses the optimum, a higher-shot run may find it. I would compare normalized frequencies and optimal-hit rates at fixed angles, not raw counts alone.”

Backup: for independent ideal draws with optimal-state probability p, the probability of seeing an optimum at least once in s shots is 1−(1−p)^s. The model's empirical optimum frequency (~11.23%) is an estimate, not a guaranteed true probability. At 10 shots, even that estimated probability implies only ~70% chance to observe an optimum; at 1,000 shots very high under the same assumptions. More shots cost more executions and can expose noise/drift; no exact histogram equality. The app supports 256–4096, while `simulate()` supports 1–16384. Section 7 has a fixed-angle 10–1000 test.

### 7. What is the difference between the Grover circuit and your QAOA circuit? Which has more gates?
“Grover normally has state preparation, an oracle that marks desired states, and a diffusion/reflection operation, repeated to amplify marked states. Our QAOA has Hadamard initialization, parameterized RZ/RZZ cost-phase gates, and RX mixers repeated for two layers. Their structures are different. Which circuit is larger depends on the problem, oracle complexity, QAOA depth, connectivity and transpilation. I can show the actual compiled depth and gate counts for my circuit here, but I cannot fairly compare them without a common benchmark.”

### 8. Why did you initialize with H gates? What exactly is superposition?
“Each qubit starts in zero. Hadamard prepares an equal superposition of zero and one. Across six qubits, the initial state has amplitudes for all 64 bitstrings and equal measurement probability. This is the starting point for shaping the distribution with cost and mixing operations. Measurement still returns one bitstring at a time.”

### 9. What are gamma and beta? How did you select their values?
“Gamma is the cost-phase parameter and beta is the mixer parameter. The values are angles in radians, not business weights. I use two layers, so four trainable parameters. COBYLA proposes them, Qiskit Statevector evaluates the expected cost, and I keep the best parameter set evaluated over three restarts.”

### 10. Why statevector? Do you calculate the exact answer classically first?
“Statevector provides the exact simulated probabilities for the current quantum circuit, which gives a clean expected-cost signal to the optimizer. We also enumerate the 64 candidate energies in this small demonstration. The MILP optimum is separately calculated as ground truth; it is not passed into the QAOA training function or substituted for the measured answer. This is a transparent small-instance research setup, not a scalable quantum runtime.”

### 11. Why use classical if we are trying to demonstrate quantum? Is QAOA better?
“Classical is currently the more practical method for this six-variable problem. I included an independent MILP so that we can quantify solution quality rather than just assume the quantum answer is good. QAOA matched the optimum and improved sampling quality relative to uniform random sampling in our recorded run. This is not evidence of speedup over MILP. A larger and more challenging benchmark is required.”

### 12. Can you improve the circuit instead of waiting for better hardware?
“Yes. The next work is to reduce problem size, exploit the sparse interaction graph, simplify redundant constraints where equivalence is proven, choose a suitable ansatz and depth, and compare compiler optimization and backend-aware qubit layout. I would track CX count, depth, feasible/optimal hit rates and execution cost. AI-assisted code or circuit suggestions can help explore options, but each modification must be validated against the objective and correctness tests.”

Backup: S05 B already violates SLA, so presolving that fixed choice makes its shared-slot conflict with S06 redundant in the feasible subspace. The current code still represents both penalties. Potential compression, not implemented. Do not promise a fixed hardware timeline or that lower depth always improves solution quality.

### 13. Is six the number of physical or logical qubits?
“Six simulated model qubits. We have not mapped them onto physical hardware or implemented quantum error correction. A real resource estimate would need a target device, topology, error rates, compiler and, if applicable, an error-correction code. Logical qubits are encoded to suppress errors, not guaranteed error-free.”

Do not repeat the transcript's hardware counts or dates as verified facts. They were discussion points, not results of this project. We have no basis here for a universal physical-to-logical conversion ratio.

### 14. What is QUBO? Why penalty instead of hard constraints?
“QUBO is Quadratic Unconstrained Binary Optimization. It combines the weighted costs with penalties for violations, so the cost can be represented with binary linear and pairwise terms. In this model the penalty exceeds the maximum possible raw score difference, ensuring an infeasible allocation cannot outrank a feasible one. QAOA can still sample invalid states, so we validate every candidate after measurement. MILP encodes the rules as explicit hard constraints.”

### 15. What is the Ising Hamiltonian? Why convert?
“It is the quantum-compatible representation of our cost function. The binary choices map to Pauli Z eigenvalues; individual terms become Z operators and pair interactions become ZZ operators. That allows us to build RZ and RZZ operations in Qiskit. The constant offset does not affect which solution is best.”

### 16. Why RX after RZ/RZZ? Why not measure directly after the cost gates?
“Cost-phase gates mark relative phases according to the objective but do not change computational-basis probabilities by themselves. RX mixing allows those amplitudes to interfere and redistribute. Without mixing, measuring the initial uniform state after diagonal cost phases alone still gives a uniform distribution.”

### 17. How do you choose the best allocation if the highest bar is a different bitstring?
“The histogram tells us frequency, not the objective ranking. I decode measured states, remove infeasible ones, and choose the lowest weighted cost among the remaining observations. Frequency is only a tie-breaker in the code. A zero optimum-hit rate can still give a feasible but suboptimal plan.”

### 18. Why noise? What noise is simulated?
“To understand sensitivity before using hardware. I inject depolarizing channels on SX/X and CX gates and symmetric readout-bit errors, with 0.2%, 2% and 1% default parameters. I compare the same trained circuit under ideal and noisy sampling. This is a synthetic model, not actual device calibration or a full hardware error model.”

### 19. Why did noisy QAOA still get the same result?
“Because even after errors, the optimum appeared among the 1,024 samples. The best observed solution remained optimal, but the frequency of feasible and optimal results decreased. Same best result does not mean noise had no impact.”

### 20. What if there is no valid result?
“If no feasible allocation exists, the app stops after the classical feasibility check. If the problem is feasible but the quantum samples contain no feasible state, the UI explicitly reports no quantum recommendation. The independent classical allocation can still be used as a separate fallback. Invalid quantum results are not repaired or relabeled as quantum successes.”

### 21. Can this run in real time or in SAP today?
“Not as a production system yet. The PoC runs locally on synthetic CSV input, with small local timing measurements. For an ERP/TMS integration we would need approved historical data, a stable data contract, security controls, SLA and throughput benchmarks, human approval and a reliable classical fallback. We have not integrated with SAP or run on a QPU.”

### 22. What is the complexity? What happens with 50 or 100 variables?
“The raw binary state space is 2^n. At 6 variables it is 64, at 10 it is 1,024, at 20 it is 1,048,576. A classical exact statevector needs 2^n complex amplitudes, so memory and compute become limiting. A 30-qubit complex128 statevector alone requires roughly 16 GiB, before overhead. Modern classical MILP can prune the search; it need not enumerate all candidates. Quantum hardware also has circuit depth, connectivity, error and measurement limitations. More qubits alone do not guarantee an advantage.”

### 23. How many gates? Circuit depth versus gate count?
“For the default p=2 model, the pre-transpilation ansatz uses 6 H, 12 RZ, 6 RZZ and 12 RX gate applications. The measured circuit is compiled into the backend basis; I can show the actual transpiled counts and depth in the UI. The recorded depth was 20. Gate count counts operations; depth is the length of the longest sequential chain, allowing independent gates to run in parallel.”

### 24. Why p=2? Can increasing layers improve results?
“Two layers are a lightweight baseline for this small example. More layers increase expressive capacity but also the number of angles, training effort and circuit depth. They can increase noise exposure and do not guarantee a better practical result. I would run a controlled p=1–4 benchmark before recommending a setting.”

### 25. Are you actually optimizing freight cost, time or emissions?
“We combine all three into one weighted objective. This is weighted-sum multi-criteria optimization, not a Pareto-front solver. SLA and exclusive slots are constraints. Changing the carbon or time weights can change which feasible plan is preferred; the default optimum is not guaranteed for other weights.”

### 26. Why did shipment-days go up from 8 to 10?
“We accepted slightly slower carrier options where they still met the agreed delivery SLA, because the weighted total was lower. This is a deliberate trade-off. If speed is more valuable to the business, they can increase the time weight.”

### 27. What would be the client benefit and how do we commercialize it?
“The measurable business opportunity is better shipment allocation under constraints, with an auditable recommendation and measurable freight, CO₂ and service KPIs. I would begin with paid discovery and a benchmark on historical client data, then integrate the best-performing classical or quantum-assisted method. The $74,000 monthly scenario is illustrative, not verified client revenue or a quantum-specific benefit.”

### 28. Which research paper did you follow?
“I implemented the standard QAOA approach introduced by Farhi, Goldstone and Gutmann and referenced the IBM Qiskit QAOA learning material. The shipment allocation formulation, data and benchmark are this PoC's own implementation. I have not reproduced a specific logistics paper or claimed its results.” See references in section 10.

### 29. How do you know the classical answer is not leaked into the quantum output?
“Look at `app.py` lines 55–60: `classical(problem)` and `train(problem,layers,restarts,maxiter,seed)` are separate calls. The optimum isn't an argument to train. In `model.py` outcome(), the best state is selected only from observed feasible counts; the optimal index is used to calculate optimal-hit rate. This is why we can compare them honestly.”

### 30. What is next, concretely?
“First, a fixed-angle shot sensitivity experiment and p/noise sweep. Second, test larger and more coupled synthetic instances and approved historical scenarios. Third, improve constraint formulation, reduce circuit depth and eliminate explicit state enumeration where possible. Finally, target hardware only after resource and performance benchmarking, with a classical production fallback.”

## 7. Shots experiment — prepare this before the call (optional, no app modification needed)

The manager specifically asked about 10 versus 1,000 shots. Your UI has 256, 512, 1024, 2048, 4096, not 10/1000. Do **not** claim you ran them unless you actually have. A fixed-angle test isolates sampling better than clicking Run repeatedly, because the app retrains whenever the scenario key changes.

Option A: use existing app controls, compare 256 vs 1024 vs 4096; rerun each. Same data, p, restarts, maxiter, noise and seed. Explain that the full pipeline reruns.

Option B: create a new `shot_sweep.py` in the project root (optional experiment; source files remain unchanged). Run it once before the demo. It trains once and holds the angle vector constant for every shot count. It uses existing functions and prints normalized rates as well as whether the best state matched the exact objective. Actual results must be obtained on your laptop; Qiskit/Aer execution of this new snippet has not been verified in the build environment.

```python
from model import load_csv, make_problem, classical, outcome, metrics
from quantum import train, simulate

p = make_problem(load_csv())
opt, _ = classical(p)
if opt is None:
    raise RuntimeError('No feasible allocation')
fit = train(p, layers=2, restarts=3, maxiter=80, seed=42)

print('Fixed trained angles:', fit['angles'])
for shots in [10, 100, 256, 1000, 1024, 4096]:
    for label, errs in [('Ideal', (0, 0, 0)), ('Noisy', (0.002, 0.02, 0.01))]:
        run = simulate(fit['circuit'], shots, 42, *errs)
        o = outcome(p, run['counts'], opt)
        best = o['best']
        state = format(best, f'0{p.n}b') if best is not None else 'NONE'
        score = metrics(p, best)['score'] if best is not None else None
        print(f'{shots:4} {label:5}  feasible={o["feasible_rate"]:.1%}  '
              f'optimal={o["optimum_rate"]:.1%}  best={state}  score={score}')
```

Command: `python shot_sweep.py`

For research-grade analysis, repeat across several simulator seeds; compare mean, variance, best-state hit probability and runtime. One fixed-seed sweep is demonstration, not statistical proof. Increasing shots does not change the exact statevector training probabilities or learned angles. Actual noisy simulation still samples the error model.

## 8. Update your deck: 5–6 slides, not formula slides

Your existing `docs/EXECUTIVE_DECK.pptx` has seven slides. You can reuse it with these minimal manual edits. This playbook does not alter the PPT or app. Manager explicitly said to mix business and technical language and use VS Code to explain algorithm. Suggested six-slide structure:

| Slide | Keep / replace | Text to show (not full speech) |
|---|---|---|
| 1. Problem & purpose | Keep original slide 1 | Competing carrier quotes, shared slot conflicts, SLA, weighted cost. Simulator-only PoC. |
| 2. Business input | Keep original slide 2 | 6 shipments / 12 quotes / 64 allocations / 18 feasible. One A/B choice per shipment. Real example S01/S02. |
| 3. Technical approach | Keep original slide 3 flow; add a simple reason under gate step | CSV → QUBO (cost + rules) → Ising (Z/ZZ) → H, RZ/RZZ, RX (prepare, correlate, mix) → COBYLA → Aer & decode. Switch to VS Code here, not equations. |
| 4. Business result | Update original slide 4 | $3890 → $3150; 680 → 543 kg; 8 → 10 days; 100% SLA, 0 conflicts. Recorded ideal/noisy QAOA matched exact MILP. No speedup claim. |
| 5. Quantum quality | Replace stale independent-reference-only wording in original slide 5 | Recorded 1024 shots each: uniform 28.13% / 1.56%, ideal 93.26% / 11.23%, noisy 83.01% / 10.25% (feasible / optimal). 240 training evaluations, depth 20. Simulator, synthetic errors. |
| 6. Next steps & commercial | Combine original slides 6 and 7 | Historical benchmark → circuit reduction & decomposition → hardware resource evaluation → integration and fallback. Illustrative economics, not promised ROI. |

Important corrections to old deck:
- Slide 4 says quantum results must be measured in live app; replace with “Recorded local Qiskit/Aer run matched exact optimum; rerun during demo.”
- Slide 5 has **NumPy reference exact probabilities** 92.7% feasible / 13.2% optimal. Those are independent theoretical checks, not the 1024-shot Aer results. Keep them in an appendix only if requested, or replace main slide with observed results above.
- Slide 7 says runtime pending. Your screenshots now show local Streamlit/Qiskit/Aer operation; update to “Local simulator dashboard executed; 8 model tests passed in build; confirm full local pytest result before demo.” Do not claim full testing without output. Do not copy numerical hardware roadmaps from the transcript.
- Keep technical terms but no long formula slides. Do not present a Grover circuit or kernel/SVM as yours. Keep reference links in speaker notes or appendix.

## 9. One-page last-minute cheat sheet

### Recorded default case — independently checked model values

| KPI | All A | Exact MILP | Ideal QAOA | Noisy QAOA |
|---|---:|---:|---:|---:|
| Freight ($) | 3890 | 3150 | 3150 | 3150 |
| Carbon (kg) | 680 | 543 | 543 | 543 |
| Total shipment-days | 8 | 10 | 10 | 10 |
| SLA (%) | 100 | 100 | 100 | 100 |
| Slot conflicts | 0 | 0 | 0 | 0 |
| Weighted score ($-equivalent) | 4078 | 3354.30 | 3354.30 | 3354.30 |
| Score gap vs exact | 723.70 | 0 | 0 | 0 |

Freight saving $740 = 19.02%; carbon saving 137 kg = 20.15%. Weighted score improvement $723.70 (not freight cash saving). This is optimization benefit compared with supplied all-A incumbent. MILP and QAOA both achieve it in the recorded case.

| Shipment | Selected | Vendor | Freight | Days / SLA | CO₂ |
|---|---|---|---:|---|---:|
| S01 Pune → Mumbai | A | Atlas Freight | $620 | 1 / 2 | 95 |
| S02 Pune → Ahmedabad | B | Swift Logistics | $530 | 2 / 2 | 110 |
| S03 Chennai → Bengaluru | A | BlueRoad | $580 | 1 / 2 | 88 |
| S04 Chennai → Hyderabad | B | EcoMove | $450 | 3 / 3 | 85 |
| S05 Delhi → Jaipur | A | Atlas Freight | $500 | 1 / 2 | 75 |
| S06 Delhi → Lucknow | B | NorthStar | $470 | 2 / 3 | 90 |

Why S02 B instead of S01 B? Both need same slot; switching S02 A→B saves more weighted cost (810−571 = 239) than switching S01 A→B (644.5−457.3 = 187.2). Why S04 B instead of S03 B? S04 weighted saving 259.5 > S03 saving 178.6. S05 B is late, so choose A; S06 B feasible and cheaper. This transparent instance can be understood even without a quantum circuit. That's a strength for correctness checking and a limitation for demonstrating quantum advantage.

### Quantum facts

- 6 simulated qubits, 64 states, 18 feasible, 1 global optimum. Three pairwise interactions. Exact optimum state 101010 (decimal 42); shipment order 010101.
- 2 QAOA layers, 4 trainable angles, 3 restarts, up to 80 evaluations per restart, recorded 240 evaluations. 1024 shots each ideal and noisy. Training ~0.948 s and depth 20 in recorded laptop run, not guaranteed future timing.
- Random theory: feasible 28.125%, optimum 1.5625%. Recorded ideal: 93.2617%, 11.2305% (955 and 115 of 1024). Recorded noisy: 83.0078%, 10.2539% (850 and 105 of 1024).
- Cost Hamiltonian penalty $1,253.10; offset 5,018.325; normalization scale 858.525. Never read exact coefficient math to manager unless asked.
- H = equal superposition. RZ = local phase. RZZ = correlated phase / possible entanglement. RX = mixing/interference. Gamma = cost angle, beta = mixing angle. COBYLA = classical optimizer. Aer = simulator. MILP = independent exact baseline.

### If you get stuck while speaking

“Let me connect this back to the business problem. The purpose of this step is to represent the cost and dependencies so that the circuit can generate candidate allocations. We then validate those candidates against the same constraints and exact benchmark.”

If asked for an unmeasured result: “That is a good extension. I have not benchmarked that case yet, so I would not give an unsupported number. The current evidence is for six qubits on the local simulator. I can evaluate the larger case with a controlled benchmark.”

If asked to finish fast: “To summarize, we encoded the allocation as QUBO, built and trained a QAOA circuit, sampled it under ideal and noisy conditions, and decoded an actionable plan. Both sampled runs matched exact MILP in the default case. Next is scaling and hardware-aware benchmarking.”

## 10. References and evidence boundary

- Primary project evidence: original `QuantumFreight.zip`, specifically `app.py`, `quantum.py`, `model.py`, `data/shipments.csv`, `docs/EXECUTIVE_DECK.pptx`, `docs/VALIDATION.txt`; source line numbers in this playbook reflect that archive. Laptop screenshots IMG_0914–IMG_0922 show the actual dashboard run. The default classical plan, objective values and three pair terms were independently recomputed from the archived source; 8 model tests passed again. The complete laptop test log and live shot-sweep results were not provided. No original code or PPT was changed.
- Your supplied demo conversations are the source for the presentation constraints: ≤15 minutes, plain-English connected explanation, real business context, code-first technical walk-through, shots sensitivity, entanglement justification, comparison and scalability/next steps. The other participants' algorithms and hardware claims are not verified for this project.
- Farhi, Goldstone, Gutmann, *A Quantum Approximate Optimization Algorithm* (2014): https://arxiv.org/abs/1411.4028 — foundational algorithm, not the source of our logistics data.
- IBM Quantum Documentation, QAOA tutorial: https://quantum.cloud.ibm.com/docs/en/tutorials/quantum-approximate-optimization-algorithm — alternating cost/mixer operators, classical parameter optimization. The IBM hardware tutorial differs from this project's local Aer implementation.
- IBM Quantum Learning, Grover's algorithm: https://quantum.cloud.ibm.com/learning/en/modules/computer-science/grovers — oracle-based marked-state search and amplitude amplification. Useful for explaining why we did not add a separate Grover stage.

**Final preparation:** first read sections 1–3 aloud while switching screens. Then rehearse code jumps in section 5, and the first twelve questions in section 6. If time permits, run the shots experiment and update the existing deck per section 8. Keep this playbook open on a second monitor or phone. Do not share it as your slides.
