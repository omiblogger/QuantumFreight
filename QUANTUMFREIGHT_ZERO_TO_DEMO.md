# QuantumFreight — Zero se project samjho

**Hindi + Hinglish | One-file study guide | Actual Python implementation**

> Pehli baar quantum padh rahe ho? Koi problem nahi. Is guide ko sequence mein padho. Maths ko ratna nahi hai; har step ka input, kaam aur output samajhna hai. Yeh demo script nahi, understanding guide hai.

## 0. Time kam hai? Yeh order follow karo

| Time | Kya padho | Goal |
|---|---|---|
| 10 min | Sections 1–3 | Business problem, binary, QUBO |
| 15 min | Sections 4–6 | Qubit, superposition, phase, gates, Ising |
| 15 min | Sections 7–9 | QAOA, training, Qiskit code |
| 10 min | Sections 10–13 | Results, noise, classical comparison, dashboard |
| 5 min | Section 14 | Khud ko test karo |

## 1. Apna project actually karta kya hai?

Socho tum logistics company ke planner ho. 6 shipments alag cities mein bhejne hain. Har shipment ke liye 2 carrier quotes hain: A aur B. Har quote ka cost, delivery time, CO₂ aur dispatch slot hai.

| Shipment | Route | A: cost / days | B: cost / days | SLA |
|---|---|---|---|---|
| S01 Electronics | Pune → Mumbai | $620 / 1 | $420 / 2 | 2 days |
| S02 Pharma | Pune → Ahmedabad | $780 / 1 | $530 / 2 | 2 days |
| S03 Auto parts | Chennai → Bengaluru | $580 / 1 | $390 / 2 | 2 days |
| S04 Textiles | Chennai → Hyderabad | $720 / 2 | $450 / 3 | 3 days |
| S05 Consumer goods | Delhi → Jaipur | $500 / 1 | $310 / 3 | 2 days |
| S06 Industrial equipment | Delhi → Lucknow | $690 / 2 | $470 / 2 | 3 days |

**Problem:** Sabse sasta quote har row se choose karna galat hai. S01 aur S02 ke B quotes same `SWIFT-W1` slot use karte hain. Ek slot mein sirf ek shipment allowed hai. S03/S04 ke B quotes bhi same slot use karte hain. S05 ka B quote 3 days leta hai, deadline 2 days hai. S05/S06 B bhi same slot share karte hain.

- SLA = Service Level Agreement, yahan maximum delivery days.
- Constraint = rule jo todna allowed nahi.
- Objective = jis value ko minimize karna hai.
- Optimization = saare rules follow karte hue best decision nikalna.
- Combinatorial optimization = multiple discrete decisions ko ek saath optimize karna.

**Scope:** Yeh carrier quote allocation hai, GPS route finding, vehicle routing, live traffic forecasting ya ML prediction nahi. CSV synthetic hai. A/B har shipment ke local quote labels hain, universal carrier names nahi.

## 2. Classical bit se binary problem kaise bani?

Bit = 0 ya 1. Hum define karte hain `x_i=0` means A, `x_i=1` means B. Ek shipment ke do options hain isliye ek bit sufficient. Six shipments = six bits. 12 quotes ka matlab 12 qubits nahi.

Example: business order `0 1 0 1 0 1` means A B A B A B. 2 shipments ke 4 plans: AA, AB, BA, BB. 6 ke 2^6 = 64. Rules lagane ke baad 18 feasible. S01/S02 pair ke 3 legal choices, S03/S04 ke 3, S05 fixed A aur S06 ke 2: 3 × 3 × 1 × 2 = 18.

**Feasible** = rules follow karta hai. **Optimal** = feasible plans mein minimum objective. Dono same nahi.

## 3. QUBO kya hai aur kyon chahiye?

Quantum circuit ko CSV, vendor name ya SLA directly samajh nahi aata. Pehle business ko mathematical cost function mein convert karna hai.

### 3.1 Weighted score

Actual code `model.py`, `make_problem()`:

```python
scores=(df.cost_usd + carbon_price*df.co2_kg/1000 + day_price*df.days).to_numpy().reshape(n,2)
```

Default carbon weight $100/tonne, time weight $15/shipment-day. S01 A = 620 + 100×95/1000 + 15×1 = **644.50**. S01 B = 420 + 100×73/1000 + 15×2 = **457.30**. Difference = −187.20. Carbon aur time weights business assumptions hain, actual invoice charges nahi.

Ek binary variable se score = A score + (B score − A score) × x. x=0 par A, x=1 par B. Yeh linear term hai.

### 3.2 Penalty kaise kaam karti hai?

S01/S02 dono B choose karne par conflict. Term `P*x0*x1` add karo.

| x0 | x1 | product | penalty |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | P |

S05 B late hai, so `P*x4` add. Code generic hai: A conflict bhi support karta hai using A indicator `1-x`, B indicator `x`.

```python
penalty=float(np.abs(scores[:,1]-scores[:,0]).sum()+1)
constant=float(scores[:,0].sum())
linear=scores[:,1]-scores[:,0]
quadratic={}
```

P = **1253.10** default data mein. Sab possible raw scores ka maximum difference 1252.10 hai. P usse bada hai, isliye agar feasible plan exist karta hai, global minimum infeasible nahi ho sakta. Lekin QAOA sampling phir bhi invalid states de sakti hai; output validation zaroori hai.

QUBO = **Quadratic Unconstrained Binary Optimization**. Quadratic = x_i*x_j tak products; binary = 0/1; unconstrained = rules penalty ke through objective mein aa gaye. Business rules remove nahi hue.

```text
C(x) = constant + sum(linear[i]*x[i])
                + sum(quadratic[i,j]*x[i]*x[j])
```

## 4. Quantum basics — bilkul zero se

### 4.1 Qubit aur quantum state

Classical bit ki value 0 ya 1 hai. Qubit ki pure state ko likhte hain `|ψ> = α|0> + β|1>`. Ket `|0>`/`|1>` basis states hain. Alpha/beta complex amplitudes hain (yahan ye symbols QAOA ke mixer beta se alag context mein hain). Probability amplitude ka absolute square hai. `|α|² + |β|² = 1`.

Example: α=1/√2, β=1/√2. Measure karne par 0 ki probability 50%, 1 ki 50%. Measurement ek outcome deta hai. Superposition ka matlab ek quantum state mein multiple basis states ki amplitudes; yeh classical random coin se alag hai kyunki relative phase interference mein matter karta hai.

### 4.2 Hadamard (H) aur superposition

Qiskit circuit initial state |000000> se start karta hai. H gate |0> ko (|0>+|1>)/√2 banata hai. Har six qubit par H lagane se 64 basis states ki equal amplitude 1/8 aur probability 1/64 = 1.5625% each.

```python
qc=QuantumCircuit(problem.n,name='QAOA'); qc.h(range(problem.n))
```

**Why?** Starting point kisi particular allocation ko favor nahi karta. Algorithm phases aur mixing se distribution change karega. 64 answers ek saath read nahi kar sakte. Ek shot = ek bitstring.

### 4.3 Phase aur interference (sabse important)

Do states dekho: `|+>=(|0>+|1>)/√2`, `|->=(|0>-|1>)/√2`. Dono ko directly measure karo to 50/50. Difference relative sign/phase hai. H lagao: |+> → |0>, |-> → |1>. Yaani same initial probabilities, different phases, different final result.

```text
|0> -- H -- H --> |0> (100%)
|0> -- H -- Z -- H --> |1> (100%)
```

Interference = amplitudes add/cancel hoti hain. Waves ki analogy: same direction mein add, opposite direction mein cancel. Probability amplitudes ka square hai, isliye phase indirectly outcome badal sakta hai. QAOA isi mechanism ko use karta hai. Cost gate alone measurement probability nahi badalta; mixer ke baad change possible hai.

### 4.4 Entanglement

Multiple qubits ki joint state kabhi individual states ke product mein express nahi hoti. Example Bell state (|00>+|11>)/√2. Measure first 0 mila to second bhi 0, first 1 mila to second bhi 1 (same basis). RZZ interactions generally entanglement generate kar sakte hain. Har RZZ har input par entangle kare, aisa nahi. Project mein slot conflict ko pair interaction se represent kiya hai.

### 4.5 Gates, circuit, Bloch sphere

Gate = mathematical operation jo state transform karta hai. Circuit = gates ka ordered sequence, wires qubits hain. Bloch sphere ek pure single-qubit state visualize karta hai; 6-qubit joint state ko ek sphere mein nahi dikha sakte. Rotation angle radians mein hai, truck direction nahi. X roughly bit flip, Z phase flip, H superposition/interference. RZ Z-axis rotation, RX X-axis rotation, RZZ joint phase rotation. Measurement unitary gate nahi, classical outcome produce karta hai.

## 5. Ising Hamiltonian — QUBO se quantum language

Hamiltonian physics mein energy operator hota hai. Yahan cost Hamiltonian business score represent karta hai, actual truck ki physical energy nahi. Pauli Z ka eigenvalue |0> par +1, |1> par −1. Humein binary 0/1 chahiye, so `x=(1-Z)/2`.

| State | Z value | (1-Z)/2 | Quote |
|---|---:|---:|---|
| 0 | +1 | 0 | A |
| 1 | −1 | 1 | B |

Pair term: `x_i*x_j=(1-Z_i-Z_j+Z_i*Z_j)/4`. Isliye QUBO linear aur quadratic terms convert hote hain:

`H_C = K + Σ h_i Z_i + Σ J_ij Z_i Z_j`

- K constant offset, sab states par same; optimum nahi badalta, global phase irrelevant.
- h single-qubit coefficient; individual quote costs aur penalties contribute karte hain.
- J pair coefficient; shared slot interactions contribute karte hain.

Actual `model.py`:

```python
offset=p.constant+float(p.linear.sum())/2; h=-p.linear/2; J={}
for (i,j),q in p.quadratic.items():
    offset+=q/4; h[i]-=q/4; h[j]-=q/4; J[i,j]=q/4
```

Har pair QUBO coefficient q ko expand karne par exactly yeh four contributions milte hain. QUBO aur Ising same allocation ka same objective represent karte hain. `scale` coefficients ko normalize karta hai, optimum change nahi karta.

## 6. QAOA kya hai? Kyon choose kiya?

**Quantum Approximate Optimization Algorithm**. Hybrid variational algorithm: quantum circuit probability distribution banata hai, classical optimizer circuit ke angles tune karta hai. Approximate ka matlab guaranteed optimum har baar nahi.

| Algorithm | Kaam | Apne project mein |
|---|---|---|
| QAOA | Discrete cost optimization | Chosen: binary objective + pair interactions |
| Grover | Marked solution search using oracle | Threshold/oracle define karke use ho sakta hai, but direct cost optimization ke liye QAOA natural fit |
| VQE | Variational minimum eigenvalue estimation | Related approach, QAOA specific alternating cost/mixer structure use karta hai |
| MILP | Classical constrained optimization | Exact benchmark, small case mein practical winner |

QAOA choose karna quantum speedup ka proof nahi. Yeh research PoC hai to demonstrate business → quantum circuit → measurement → decision.

## 7. QAOA circuit — ek-ek gate samjho

```text
Initial |0...0> → H on all qubits
                → Cost phase (RZ + RZZ, gamma1)
                → Mixer (RX, beta1)
                → Cost phase (RZ + RZZ, gamma2)
                → Mixer (RX, beta2)
                → Measurement (training ke baad)
```

`p=2` means two cost/mixer layers, not two qubits. Four trainable angles: gamma1, beta1, gamma2, beta2.

| Gate | Actual code | Kyon |
|---|---|---|
| H | `qc.h(range(problem.n))` | Equal starting superposition |
| RZ | `qc.rz(2*v/scale*gamma,i)` | Individual Z coefficient ke hisab se phase |
| RZZ | `qc.rzz(2*v/scale*gamma,i,j)` | Joint ZZ coefficient ke hisab se phase |
| RX | `qc.rx(2*beta,i)` | Basis states ki amplitudes mix karna |

Gamma cost phase ki strength; beta mixing strength. Ye values classical optimizer find karta hai. RZ(θ)=exp(−iθZ/2), so θ=2γh/scale gives desired cost evolution. RZZ aur RX mein bhi factor 2 isi gate convention ki wajah se. `i` complex imaginary unit in formula; Python loop index i alag hai.

Mixer Hamiltonian `H_B=Σ X_i` hai. RX gates neighboring bitstrings ki amplitudes mix karte hain (one-bit flips). Interference se low-cost states ki probability badh sakti hai; every layer/every state par guarantee nahi.

## 8. Actual quantum.py — build aur train

### 8.1 build_ansatz(problem,layers)

```python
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
return qc,theta,offset,scale
```

`ParameterVector` symbolic placeholders banata hai, numbers baad mein fill honge. `QuantumCircuit` circuit object. Near-zero coefficients skip karne se useless gates avoid. `ansatz` = parameterized trial circuit structure. Return circuit + parameter list + normalization information.

### 8.2 train(): optimizer ko kaise pata chalega best angles?

Statevector = all basis amplitudes ka array. Six qubits ke 64 complex numbers. Simulator inhe calculate kar sakta hai. Real hardware se directly full statevector nahi milta.

```python
values=(problem.energies-offset)/scale
# Inside objective(x):
circuit=qc.assign_parameters(dict(zip(theta,x)))
probs=Statevector.from_instruction(circuit).probabilities()
expectation=float(probs@values)
```

1. `x` yahan angle vector hai, shipment binary vector nahi.
2. `zip` theta placeholders ko numeric angles se pair karta hai.
3. `assign_parameters` actual runnable circuit banata hai.
4. Statevector simulator amplitudes calculate karta hai; `.probabilities()` absolute squares.
5. `@` dot product = probability-weighted average penalized energy.

Example: plan A energy 100 probability .8; plan B energy 300 probability .2. Expected energy = .8×100 + .2×300 = 140. Agar optimizer A ki probability .9 kar de, expectation 120. Goal expectation minimize karna, directly exact answer hard-code nahi.

```python
initial=np.tile([0.65,0.35],layers) if r==0 else rng.uniform(-np.pi,np.pi,2*layers)
minimize(objective,initial,method='COBYLA',options={'maxiter':maxiter,'rhobeg':0.5,'tol':1e-4})
```

COBYLA = Constrained Optimization BY Linear Approximations. Derivative-free classical optimizer; objective evaluate karke local approximation se next angles try karta hai. Is project mein angle optimization par explicit constraints nahi. First start [.65,.35,.65,.35], next random starts. Three restarts local bad solutions ka risk reduce karte hain, global guarantee nahi. Default max 80 objective evaluations per restart (up to ~240, actual history count dekho). Seed 42 reproducibility ke liye. `rhobeg` initial search step scale; `tol` stopping precision control.

`best_value` aur `best` har evaluation mein best expectation/angles save karte hain. Finally bound circuit return hota hai. Training uses exact simulated probabilities, **not 1024 shots per evaluation**. Is implementation mein all 64 energies pehle classical enumerate hoti hain; isliye scalable quantum advantage claim nahi.

## 9. Measurement, Aer, noise aur decode

Actual `simulate()`:

```python
measured=circuit.copy(); measured.measure_all()
basis=['rz','sx','x','cx']
compiled=transpile(measured,basis_gates=basis,optimization_level=1,seed_transpiler=seed)
backend=AerSimulator(max_parallel_threads=2) # ideal branch
result=backend.run(compiled,shots=shots,seed_simulator=seed).result()
```

Copy original trained circuit preserve karta hai. `measure_all` classical registers mein outcomes store karne ke measurements add karta hai. `transpile` logical gates ko selected basis gates mein decompose/optimize karta hai. SX = square-root X; CX = controlled X (control 1 ho to target flip). Depth = sequential gate layers, gate count = total operations, same nahi. Aer = classical computer par quantum circuit simulation. Qiskit SDK circuit build karta hai, Aer execution simulate karta hai. No Azure Quantum / IBM QPU connection.

Shot = circuit prepare, execute, measure once. 1024 shots = 1024 outcomes, unique outcomes max 64. `get_counts()` dictionary e.g. `{'101010':115, ...}` (illustrative count; actual run dekho). Count / shots empirical probability.

### Endianness: sabse common confusion

Qiskit displayed string `101010` is q5 q4 q3 q2 q1 q0. Rightmost bit q0. Business order q0…q5 = `010101` → A B A B A B. Integer `int('101010',2)=42`.

```python
states=((np.arange(2**n)[:,None] >> np.arange(n)) & 1).astype(int)
# decode:
return p.data.iloc[2*np.arange(p.n)+p.states[index]].copy().reset_index(drop=True)
```

`>>` bit shift; `& 1` extracts bit. `states[42]` = [0,1,0,1,0,1]. Data sorted shipment then A/B; row indices 0,3,4,7,8,11. Decode retrieves actual quote rows. `outcome()` counts strings to integers, filters measured feasible states, chooses minimum energy (ties prefer higher count, then smaller index). Most frequent state necessarily optimal nahi. No invalid shot repair, no classical answer substitution. No feasible shot → no quantum recommendation.

### Noise kya hai?

Real quantum gates imperfect ho sakte hain, environment interaction se coherence lose ho sakti hai, measurement error ho sakta hai. Yahan synthetic error channels use kiye, real hardware calibration nahi.

```python
noise=NoiseModel()
if one: noise.add_all_qubit_quantum_error(depolarizing_error(one,1),['sx','x'])
if two: noise.add_all_qubit_quantum_error(depolarizing_error(two,2),['cx'])
if readout: noise.add_all_qubit_readout_error(ReadoutError([[1-readout,readout],[readout,1-readout]]))
```

Defaults 0.2% single-qubit depolarizing parameter, 2% two-qubit, 1% readout flip. Depolarizing channel state ko mixed/noisy banata hai; parameter ko exact observed bit flip probability mat bolo. RZ par noise attach nahi kiya. Readout matrix diagonal .99, off-diagonal .01. Same ideal-trained angles se ideal and noisy sampling; noisy retraining nahi. Error correction implemented nahi. Physical qubit vs logical qubit: logical error-protected encoding many physical qubits use kar sakta hai; fixed universal ratio nahi. Six here model/simulated circuit qubits hain.

## 10. Classical benchmark — MILP kyon?

MILP = Mixed Integer Linear Programming. Actual `classical()` independent SciPy solver use karta hai. Har quote ke liye binary y[i,a] (12 variables). `y[i,A]+y[i,B]=1`; each slot sum ≤1; late quote upper bound 0. Objective linear weighted quote score. `milp(... integrality=np.ones(m), bounds=Bounds(...), constraints=LinearConstraint(...))` solver ko integer variables aur rules deta hai. `mip_rel_gap=0.0`, time limit 10 seconds; failure raise hota hai, infeasible status separately handled. Successful exact result benchmark hai. MILP ko QAOA train karne ke liye answer feed nahi hota; optimum sirf comparison ke liye `outcome()` ko diya jata hai.

## 11. Results ko actually samjho

Default synthetic dataset ka exact optimal allocation:

| Shipment | Quote | Cost | Days | CO₂ kg |
|---|---|---:|---:|---:|
| S01 | A | 620 | 1 | 95 |
| S02 | B | 530 | 2 | 110 |
| S03 | A | 580 | 1 | 88 |
| S04 | B | 450 | 3 | 85 |
| S05 | A | 500 | 1 | 75 |
| S06 | B | 470 | 2 | 90 |
| Total | | 3150 | 10 | 543 |

| KPI | All A | Optimum |
|---|---:|---:|
| Freight | $3890 | $3150 |
| CO₂ | 680 kg | 543 kg |
| Shipment-days | 8 | 10 |
| SLA | 100% | 100% |
| Conflicts | 0 | 0 |
| Weighted score | 4078 | 3354.30 |

Savings $740 = 19.02%; carbon reduction 137 kg = 20.15%. Days sum hai, overall delivery duration nahi. Weighted score 3150 + 54.30 + 150 = 3354.30. Tradeoff: some shipments slower but within SLA. Savings all-A baseline se hain, quantum vs MILP se nahi.

Earlier project video notes record ideal feasible ~93.26%, noisy ~83.01%, optimum ~11.23% and ~10.25% respectively; these are recorded run figures, not guaranteed or independently rerun here. Uniform theoretical feasible 18/64=28.125%, optimum 1/64=1.5625%. Independent NumPy reference calculation from original project: ideal feasible ~92.71%, optimum ~13.22% (exact probabilities, not sampled counts). Different metrics/runs ko mix mat karo. Feasible rate = valid shots / all shots. Optimal rate = globally optimal shots / all shots. Zero score gap means best sampled feasible plan matched MILP. Noise can lower probability yet best sample still match.

## 12. End-to-end code map — kaunsi file kya karti hai?

| File/function | Input → work → output |
|---|---|
| `data/shipments.csv` | 12 quote rows → business input |
| `model.py/load_csv` | CSV → pandas DataFrame |
| `validate` | Check columns, numeric ranges, exactly A/B, 1–10 shipments → sorted data |
| `make_problem` | Data + weights → scores, late flags, conflicts, QUBO, 2^n states, energies, feasible mask |
| `ising` | QUBO → offset,h,J |
| `classical` | Problem → exact MILP index + elapsed time |
| `quantum.py/build_ansatz` | Ising + p → symbolic circuit |
| `train` | Circuit + energies → trained angles, circuit, history |
| `simulate` | Trained circuit + shots/noise → counts, depth, timing |
| `model.py/outcome` | Counts + feasibility → best observed plan index, rates |
| `decode`, `metrics` | Index → quote rows + KPIs |
| `app.py` | Streamlit UI → orchestrates all steps and renders results |
| `reference_check.py` | Independent NumPy amplitude math, not Qiskit fallback |
| `smoke_demo.py` | Terminal integration check using actual Qiskit/Aer |
| `tests/` | Model constraints, mapping, quantum checks |

`Problem` dataclass groups related fields; NumPy arrays vectorize state/energy calculations; Pandas handles tabular input; SciPy provides MILP and COBYLA; Plotly charts; Streamlit UI. `reference_check.py` initializes equal complex amplitudes, multiplies by `exp(-1j*gamma*energies)` for cost phase and combines amplitudes using XOR bit flips for RX. Independent math check, not hardware.

### app.py execution order

Sidebar controls → load/validate data → `make_problem` → click Run → `classical` → `train` → `simulate` ideal → `simulate` noisy → save in `st.session_state` → `outcome` → `metrics`/`decode` → charts. SHA256 of data/config invalidates stale results when inputs change. `st.stop()` prevents invalid output.

| Dashboard tab | Meaning |
|---|---|
| Business decision | Recommended observed plan, exact plan, costs, carbon, CSV export |
| Quantum lab | Expected-energy history, best-so-far, measured bitstring histogram, depth |
| Noise & benchmark | Uniform vs ideal vs noisy probabilities and timings |
| QUBO / circuit | Formula, coefficients, circuit representation |
| Commercial value | Illustrative savings scenario, not guaranteed ROI |

## 13. Limitations and running the project

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest -q
python smoke_demo.py
python -m streamlit run app.py
```

Already installed environment? Last command sufficient for UI. Use approved work environment. No cloud keys required. Current guide does not modify source code or rerun Qiskit.

Classical statevector storage grows 2^n: 30 qubits × complex128 amplitudes = 2^30 ×16 bytes ≈16 GiB before overhead. Actual code caps at 10 shipments. MILP need not enumerate all states; sophisticated solvers prune. This QAOA implementation explicitly enumerates states, trains with statevector and samples on CPU, so no quantum advantage, production latency, real hardware or guaranteed scaling claim. Larger problem requires different modeling/benchmarking. Future QPU testing requires backend-specific transpilation, noise calibration, connectivity, cost and error mitigation. Not implemented here.

## 14. Last-minute self-check (answers included)

| Question | Answer |
|---|---|
| Why not choose cheapest row? | Shared slots and SLA make decisions dependent. |
| Why six qubits? | One binary A/B choice per shipment. |
| Superposition? | Multiple basis amplitudes in one quantum state; one measurement gives one outcome. |
| Why H? | Equal initial amplitudes across 64 allocations. |
| Why QUBO? | Express cost and rule violations in binary quadratic math. |
| Why Ising? | Translate binary variables into Z and ZZ operators for gates. |
| Why RZ/RZZ? | Encode single and pair cost terms as relative phase. |
| Why RX? | Mix amplitudes so phase can affect measurement probabilities. |
| Why gamma/beta? | Adjustable cost and mixer strengths. |
| Why COBYLA? | Tune angles using simulated expected cost without gradients. |
| Why p=2? | Small illustrative circuit depth/expressivity tradeoff; not proven optimal p. |
| Why shots? | Repeated measurement estimates distribution. |
| Why noise? | Test sensitivity to illustrative gate/readout errors. |
| Why MILP? | Independent exact classical benchmark. |
| Is it faster than classical? | Not demonstrated; small classical case is practical winner. |
| What is final output? | Best measured valid carrier allocation and business KPIs. |

**Mental model:** CSV → binary choices → weighted cost + penalties (QUBO) → Z/ZZ (Ising) → H creates superposition → RZ/RZZ cost phase → RX mixing → COBYLA tunes angles → Aer shots → decode and validate → compare with MILP.

### Source and verification note

Based on the original `QuantumFreight.zip` source (`model.py`, `quantum.py`, `app.py`, `reference_check.py`, `smoke_demo.py`, `data/shipments.csv`) and earlier `QuantumFreight_Video_Notes.md`. Code excerpts are actual source or explicitly shortened branches; conceptual examples are labeled. This is a new study guide, not a source code change. Recorded run numbers are distinguished from theoretical/reference numbers; no new Qiskit execution or live GitHub verification performed. Save this file under `docs/` in your repository.
