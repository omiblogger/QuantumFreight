# Source walkthrough — study with VS Code open

Every numbered source line is reproduced below, grouped by purpose, followed by plain-language explanation. Blank lines are visual separators; docstrings document purpose. Semicolons separate multiple statements in a single line. Line numbers match the delivered source files.

## model.py

### Lines 1–13: Imports & schema

```python
  1 | """Pure business model; no quantum dependency. All money in USD."""
  2 | from dataclasses import dataclass
  3 | from itertools import combinations
  4 | from pathlib import Path
  5 | from time import perf_counter
  6 | import numpy as np
  7 | import pandas as pd
  8 | from scipy.optimize import milp, Bounds, LinearConstraint
  9 | 
 10 | COLUMNS = ['shipment_id','product','origin','destination','sla_days','option','vendor','slot','cost_usd','days','co2_kg']
 11 | TEXT = ['shipment_id','product','origin','destination','option','vendor','slot']
 12 | NUM = ['sla_days','cost_usd','days','co2_kg']
 13 | MAX_SHIPMENTS = 10
```

dataclass makes a structured object; combinations yields distinct shipment pairs; Path locates local CSV; perf_counter measures elapsed seconds. NumPy arrays support vector math, pandas reads and filters rows, SciPy milp/Bounds/LinearConstraint solve the classical integer optimization. COLUMNS is the required schema; TEXT and NUM specify types. MAX_SHIPMENTS limits simulator complexity.

### Lines 15–31: Problem object

```python
 15 | @dataclass
 16 | class Problem:
 17 |     data: pd.DataFrame
 18 |     n: int
 19 |     ids: list
 20 |     scores: np.ndarray
 21 |     late: np.ndarray
 22 |     conflicts: list
 23 |     penalty: float
 24 |     constant: float
 25 |     linear: np.ndarray
 26 |     quadratic: dict
 27 |     states: np.ndarray
 28 |     energies: np.ndarray
 29 |     feasible: np.ndarray
 30 |     carbon_price: float
 31 |     day_price: float
```

The decorator generates constructor and representation. data is the sorted quote table; n is the shipment count; ids maps q_i to shipment; scores is n×2 weighted cost; late is n×2 SLA flag; conflicts stores tuples (i,a,j,b); penalty is violation charge; constant, linear and quadratic define QUBO; states lists all binary assignments; energies holds objective including penalty; feasible is a Boolean mask; carbon_price/day_price preserve scenario weights.

### Lines 34–36: CSV loading

```python
 34 | def load_csv(source=None):
 35 |     """Read default data or uploaded CSV; reject missing/ambiguous inputs."""
 36 |     return pd.read_csv(source if source is not None else Path(__file__).parent/'data'/'shipments.csv', dtype={k:str for k in TEXT})
```

source=None means built-in sample; if uploaded, pandas reads the supplied file object. dtype forces identifiers/text to stay strings (e.g., leading zeros). Missing inputs are rejected by validate, not by this function alone.

### Lines 39–61: Validate input

```python
 39 | def validate(df):
 40 |     missing = set(COLUMNS) - set(df.columns)
 41 |     if missing:
 42 |         raise ValueError(f'Missing columns: {sorted(missing)}')
 43 |     df = df[COLUMNS].copy()
 44 |     for k in TEXT:
 45 |         if df[k].isna().any() or df[k].astype(str).str.strip().eq('').any():
 46 |             raise ValueError(f'Empty value in {k}')
 47 |         df[k] = df[k].astype(str).str.strip()
 48 |     for k in NUM:
 49 |         df[k] = pd.to_numeric(df[k], errors='raise')
 50 |         if not np.isfinite(df[k]).all() or (df[k]<0).any() or (df[k]>1e9).any():
 51 |             raise ValueError(f'{k} must be finite and between 0 and 1e9')
 52 |     ids = df.shipment_id.unique()
 53 |     if not 1 <= len(ids) <= MAX_SHIPMENTS:
 54 |         raise ValueError(f'Use 1–{MAX_SHIPMENTS} shipments (two options each).')
 55 |     for sid, group in df.groupby('shipment_id'):
 56 |         if len(group)!=2 or set(group.option)!= {'A','B'}:
 57 |             raise ValueError(f'{sid}: exactly one A and one B required')
 58 |         for k in ['product','origin','destination','sla_days']:
 59 |             if group[k].nunique()!=1:
 60 |                 raise ValueError(f'{sid}: inconsistent {k}')
 61 |     return df.sort_values(['shipment_id','option']).reset_index(drop=True)
```

Take required-column set difference; raise error if missing. Copy to avoid modifying user input. For each text column reject null/empty, trim spaces. Convert each numeric column with errors=raise, reject infinity/NaN/negative/out-of-range. Count distinct shipment IDs; enforce 1–10. Group by shipment, require two rows exactly A/B, ensure product/origin/destination/SLA identical across quotes. Sort by shipment and option so index 2i is A, 2i+1 is B. Reset integer index.

### Lines 64–75: Business to binary

```python
 64 | def make_problem(df, carbon_price=100.0, day_price=15.0):
 65 |     """x_i=0 selects A, 1 selects B. Build exact quadratic penalty model."""
 66 |     if not all(np.isfinite(v) and 0 <= v <= 1e6 for v in [carbon_price,day_price]):
 67 |         raise ValueError('Weights must be finite and nonnegative (max 1e6).')
 68 |     df=validate(df)
 69 |     ids=df.shipment_id.unique().tolist(); n=len(ids)
 70 |     scores=(df.cost_usd + carbon_price*df.co2_kg/1000 + day_price*df.days).to_numpy().reshape(n,2)
 71 |     late=(df.days>df.sla_days).to_numpy().reshape(n,2)
 72 |     slots=df.slot.to_numpy().reshape(n,2)
 73 |     conflicts=[(i,a,j,b) for i,j in combinations(range(n),2) for a in (0,1) for b in (0,1) if slots[i,a]==slots[j,b]]
 74 |     # A feasible cost can differ from any other raw cost by at most this range.
 75 |     penalty=float(np.abs(scores[:,1]-scores[:,0]).sum()+1)
```

Function defaults are illustrative weights. Validate weights and dataset. Collect sorted unique IDs and n. Weighted score = USD freight + carbon price×kg/1000 + day weight×days; reshape to n×2. Late if quoted days > SLA; slots map quotes to exclusive resources. Iterate unordered pairs of shipments and both binary choices; append a conflict for equal slot IDs. P=sum absolute option score differences +1; exceeds full possible raw cost range.

### Lines 76–86: QUBO coefficients

```python
 76 |     constant=float(scores[:,0].sum()); linear=scores[:,1]-scores[:,0]; quadratic={}
 77 |     # Selection indicator for option a: u+v*x, with A=(1,-1), B=(0,1).
 78 |     def indicator(a): return (1-a,2*a-1)
 79 |     for i in range(n):
 80 |         for a in (0,1):
 81 |             if late[i,a]:
 82 |                 u,v=indicator(a); constant+=penalty*u; linear[i]+=penalty*v
 83 |     for i,a,j,b in conflicts:
 84 |         u,v=indicator(a); w,z=indicator(b)
 85 |         constant+=penalty*u*w; linear[i]+=penalty*v*w; linear[j]+=penalty*u*z
 86 |         quadratic[i,j]=quadratic.get((i,j),0.0)+penalty*v*z
```

Start constant as total all-A weighted score, linear as B-minus-A, quadratic empty. Indicator(a) returns (u,v) with u+v*x=1 when option a selected. For every late option add P*(u+v*x) to constant/linear. For each conflicting pair expand P*(u+v*x_i)*(w+z*x_j): add P*u*w to constant, P*v*w and P*u*z to corresponding linear terms, P*v*z to quadratic. Accumulate multiple terms for same pair.

### Lines 87–94: Exhaustive simulator energy table

```python
 87 |     # Index k is Qiskit's little-endian basis integer; x0 is least significant.
 88 |     states=((np.arange(2**n)[:,None] >> np.arange(n)) & 1).astype(int)
 89 |     violations=late[np.arange(n)[None,:],states].sum(axis=1).astype(int)
 90 |     for i,a,j,b in conflicts:
 91 |         violations+=((states[:,i]==a)&(states[:,j]==b)).astype(int)
 92 |     energies=constant+states@linear
 93 |     for (i,j),q in quadratic.items(): energies+=q*states[:,i]*states[:,j]
 94 |     return Problem(df,n,ids,scores,late,conflicts,penalty,constant,linear,quadratic,states,energies,violations==0,carbon_price,day_price)
```

Generate integers 0..2^n−1; right-shift by each qubit index then bitwise AND 1 to get an array of 0/1 choices. Index late matrix by shipment and chosen option, sum violations across shipments. For each conflict add Boolean simultaneous selection. Compute constant + matrix product of states and linear coefficients; add quadratic products for each pair. Return all fields with feasibility equal to zero violations. Exponential enumeration is intentionally limited to small simulator cases.

### Lines 97–102: Ising transform

```python
 97 | def ising(p):
 98 |     """Substitute x=(1-Z)/2. Return offset, h, J in USD objective units."""
 99 |     offset=p.constant+float(p.linear.sum())/2; h=-p.linear/2; J={}
100 |     for (i,j),q in p.quadratic.items():
101 |         offset+=q/4; h[i]-=q/4; h[j]-=q/4; J[i,j]=q/4
102 |     return offset,h,J
```

Substitute x=(1−Z)/2. Linear term contributes half to offset and negative half to h. Each quadratic contributes q/4 to offset and J, subtract q/4 from both h entries. Return coefficients, not a measured solution.

### Lines 105–112: Bit decoding

```python
105 | def bits_to_index(bits):
106 |     return sum(int(b)<<i for i,b in enumerate(bits))
107 | 
108 | 
109 | def decode(p,index):
110 |     """Decode measured integer to shipment rows, preserving business order."""
111 |     if not 0<=index<len(p.states): raise ValueError('Invalid basis state')
112 |     return p.data.iloc[2*np.arange(p.n)+p.states[index]].copy().reset_index(drop=True)
```

bits_to_index uses each bit times 2^i (left shift); Qiskit display is reversed relative to shipment order. Check index bounds then choose row 2i+bit, copy/reset table. This translates measured state to selected quotes.

### Lines 115–120: Business KPI

```python
115 | def metrics(p,index):
116 |     plan=decode(p,index)
117 |     return dict(cost=float(plan.cost_usd.sum()), co2=float(plan.co2_kg.sum()),
118 |                 days=float(plan.days.sum()), sla=float((plan.days<=plan.sla_days).mean()*100),
119 |                 conflicts=int(sum(max(0,int(c)*(int(c)-1)//2) for c in plan.slot.value_counts())),
120 |                 score=float(p.scores[np.arange(p.n),p.states[index]].sum()), feasible=bool(p.feasible[index]))
```

Decode first. Sum dollars, carbon and shipment-days; SLA = fraction of rows on time times 100. Count each pair of duplicate slot uses as a conflict, c(c−1)/2. Weighted score from selected entries; feasible from mask. Score is not cash spend.

### Lines 123–137: Independent classical solver

```python
123 | def classical(p):
124 |     """Independent exact MILP: binary y[i,a], one option, SLA and slot capacity."""
125 |     start=perf_counter(); m=2*p.n; rows=[]; lb=[]; ub=[]
126 |     for i in range(p.n):
127 |         r=np.zeros(m); r[2*i:2*i+2]=1; rows.append(r); lb.append(1); ub.append(1)
128 |     for _,group in p.data.groupby('slot'):
129 |         r=np.zeros(m); r[group.index]=1; rows.append(r); lb.append(0); ub.append(1)
130 |     result=milp(p.scores.ravel(), integrality=np.ones(m), bounds=Bounds(np.zeros(m),1-p.late.ravel().astype(int)),
131 |                 constraints=LinearConstraint(np.array(rows),lb,ub), options={'mip_rel_gap':0.0,'time_limit':10})
132 |     elapsed=perf_counter()-start
133 |     if result.status==2: return None,elapsed
134 |     if not result.success: raise RuntimeError(f'MILP failed: {result.message}')
135 |     index=bits_to_index(np.argmax(result.x.reshape(p.n,2),axis=1))
136 |     if not p.feasible[index]: raise RuntimeError('MILP returned invalid allocation')
137 |     return index,elapsed
```

Start clock. Create 2n binary decision variables (one per quote), plus constraint rows and bounds. Each shipment row enforces sum of its two decisions =1. Each slot row enforces sum of decisions using slot ≤1. MILP objective is flattened weighted score; integrality all ones, lower zero, upper one except late options upper zero. LinearConstraint packs rows with lower/upper bounds. Request zero relative MIP gap with 10 second limit; if infeasible return None, if other failure raise. Decode each chosen option from two solver values via argmax. Check independent mask before returning result and time.

### Lines 140–152: Incumbent & measured result

```python
140 | def incumbent(p):
141 |     """Option A is the supplied incumbent; do not invent a baseline if invalid."""
142 |     return 0 if p.feasible[0] else None
143 | 
144 | 
145 | def outcome(p,counts,optimal):
146 |     """Rank only measured feasible states; invalid shots are never repaired."""
147 |     total=sum(counts.values()); indices={int(k.replace(' ',''),2):int(v) for k,v in counts.items()}
148 |     valid=[k for k in indices if p.feasible[k]]
149 |     best=min(valid,key=lambda k:(p.energies[k],-indices[k],k)) if valid else None
150 |     opt_hits=sum(v for k,v in indices.items() if p.feasible[k] and optimal is not None and np.isclose(p.energies[k],p.energies[optimal],rtol=1e-10,atol=1e-7))
151 |     return dict(best=best,feasible_rate=sum(indices[k] for k in valid)/total if total else 0,
152 |                 optimum_rate=opt_hits/total if total else 0, counts=indices,shots=total)
```

All A index 0 is baseline only when feasible. Counts are Qiskit bitstrings; strip spaces and parse base 2. Only retain states with feasible mask. Choose minimal energy among observed feasible states, break ties by larger count then state index. Count all feasible measured optimal states using numerical tolerance, including ties. Divide by total shots to produce feasible and optimum rates. No repair or replacement by classical answer.

## quantum.py

### Lines 1–10: Imports

```python
  1 | """QAOA with explicit Qiskit gates, exact training and Aer shot simulation."""
  2 | from time import perf_counter
  3 | import numpy as np
  4 | from scipy.optimize import minimize
  5 | from qiskit import QuantumCircuit, transpile
  6 | from qiskit.circuit import ParameterVector
  7 | from qiskit.quantum_info import Statevector
  8 | from qiskit_aer import AerSimulator
  9 | from qiskit_aer.noise import NoiseModel, depolarizing_error, ReadoutError
 10 | from model import ising
```

perf_counter measures time; NumPy does arrays/random; minimize is SciPy classical optimizer; QuantumCircuit constructs gates; transpile compiles to basis; ParameterVector holds trainable symbolic angles; Statevector computes ideal amplitudes; AerSimulator executes local sampling; NoiseModel, depolarizing_error and ReadoutError model errors. ising is our business Hamiltonian conversion.

### Lines 13–18: Build parameterized circuit

```python
 13 | def build_ansatz(problem,layers):
 14 |     """H_C = sum h_i Z_i + sum J_ij Z_i Z_j; H_B = sum X_i."""
 15 |     offset,h,J=ising(problem)
 16 |     scale=max(1.0,float(np.max(np.abs(h))),max((abs(v) for v in J.values()),default=0.0))
 17 |     theta=ParameterVector('theta',2*layers)
 18 |     qc=QuantumCircuit(problem.n,name='QAOA'); qc.h(range(problem.n))
```

Get offset/h/J; normalize by max absolute coefficient (at least one), keeping minimizer unchanged. Allocate two parameters per layer. Create n-qubit register and H on each qubit, establishing equal-amplitude superposition over all allocations.

### Lines 19–26: QAOA gate layers

```python
 19 |     for layer in range(layers):
 20 |         gamma,beta=theta[2*layer],theta[2*layer+1]
 21 |         for i,v in enumerate(h):
 22 |             if abs(v)>1e-12: qc.rz(2*v/scale*gamma,i)
 23 |         for (i,j),v in J.items():
 24 |             if abs(v)>1e-12: qc.rzz(2*v/scale*gamma,i,j)
 25 |         for i in range(problem.n): qc.rx(2*beta,i)
 26 |     return qc,theta,offset,scale
```

For each layer select gamma/beta symbolic parameters. For each nonzero h add RZ with angle 2hγ/scale (phase e^−iγhZ/scale). For each nonzero J add RZZ for interacting pair with angle 2Jγ/scale. For every qubit add RX(2β), the mixer. Cost phase + mixer changes state probabilities through interference. Return circuit, parameters, offset and normalization scale.

### Lines 29–35: Training setup

```python
 29 | def train(problem,layers=2,restarts=3,maxiter=80,seed=42):
 30 |     """COBYLA updates angles using exact simulated expectation, not oracle optimum."""
 31 |     if not 1<=layers<=4 or not 1<=restarts<=5 or not 10<=maxiter<=300:
 32 |         raise ValueError('Training controls outside supported range')
 33 |     start=perf_counter(); qc,theta,offset,scale=build_ansatz(problem,layers)
 34 |     values=(problem.energies-offset)/scale
 35 |     rng=np.random.default_rng(seed); history=[]; best=None; best_value=float('inf')
```

Validate limits; start wall clock. Build circuit once. Remove constant and divide by scale for objective. Seed random generator for repeatability; list records evaluations; start with no best angles and infinity as best cost.

### Lines 36–44: Classical optimizer objective

```python
 36 |     for r in range(restarts):
 37 |         def objective(x):
 38 |             nonlocal best,best_value
 39 |             circuit=qc.assign_parameters(dict(zip(theta,x)))
 40 |             probs=Statevector.from_instruction(circuit).probabilities()
 41 |             expectation=float(probs@values)
 42 |             history.append({'evaluation':len(history)+1,'restart':r+1,'expected_energy':expectation*scale+offset})
 43 |             if expectation<best_value: best_value=expectation; best=np.array(x).copy()
 44 |             return expectation
```

For each restart define callable objective(x). nonlocal permits updating outer best variables. Bind numeric angle values by zipping symbolic parameters and x. Statevector.from_instruction computes exact amplitudes without shots; probabilities gives absolute square in basis order. Dot product with energy table is expected scaled energy. Record unscaled expected energy and restart; keep best evaluated vector copy. Return expectation to optimizer.

### Lines 45–49: Fit and return

```python
 45 |         initial=np.tile([0.65,0.35],layers) if r==0 else rng.uniform(-np.pi,np.pi,2*layers)
 46 |         minimize(objective,initial,method='COBYLA',options={'maxiter':maxiter,'rhobeg':0.5,'tol':1e-4})
 47 |     bound=qc.assign_parameters(dict(zip(theta,best)))
 48 |     return dict(circuit=bound,angles=best,history=history,seconds=perf_counter()-start,scale=scale,offset=offset,
 49 |                 expectation=best_value*scale+offset)
```

First restart uses deterministic [0.65,0.35] repeated; subsequent restarts random uniform angles. COBYLA iteratively explores derivative-free objective; rhobeg is initial trust-region radius, tol target tolerance, maxiter budget. Bind best observed angles to original circuit. Return circuit, angles, convergence history, elapsed time, scale/offset and energy in original units.

### Lines 52–57: Sampling preparation

```python
 52 | def simulate(circuit,shots=1024,seed=42,one=0.0,two=0.0,readout=0.0):
 53 |     """Same compiled circuit for ideal and synthetic noisy Aer experiments."""
 54 |     if not 1<=shots<=16384 or not all(0<=v<=0.2 for v in [one,two,readout]):
 55 |         raise ValueError('Shots or error rates outside supported range')
 56 |     start=perf_counter(); measured=circuit.copy(); measured.measure_all()
 57 |     basis=['rz','sx','x','cx']; compiled=transpile(measured,basis_gates=basis,optimization_level=1,seed_transpiler=seed)
```

Validate shots and error ranges. Copy trained circuit to avoid mutating it; measure_all appends measurements. Transpile to rz/sx/x/cx basis with fixed seed and optimization level 1. No physical device target or connectivity imposed.

### Lines 58–66: Aer ideal/noisy execution

```python
 58 |     noise=NoiseModel()
 59 |     if one: noise.add_all_qubit_quantum_error(depolarizing_error(one,1),['sx','x'])
 60 |     if two: noise.add_all_qubit_quantum_error(depolarizing_error(two,2),['cx'])
 61 |     if readout: noise.add_all_qubit_readout_error(ReadoutError([[1-readout,readout],[readout,1-readout]]))
 62 |     backend=AerSimulator(noise_model=noise,max_parallel_threads=2) if one or two or readout else AerSimulator(max_parallel_threads=2)
 63 |     result=backend.run(compiled,shots=shots,seed_simulator=seed).result()
 64 |     if not result.success: raise RuntimeError(str(result.status))
 65 |     return dict(counts=result.get_counts(),seconds=perf_counter()-start,depth=compiled.depth(),
 66 |                 gates=dict(compiled.count_ops()),compiled=compiled)
```

Construct empty NoiseModel. If one>0 add one-qubit depolarizing channel on sx/x (RZ assumed virtual); if two>0 add 2-qubit channel on cx; if readout>0 add symmetric probability matrix P(measured|prepared). Create local AerSimulator with noise or ideal one, limited threads. backend.run submits local job, result waits synchronously. If not successful raise error. Return actual counts, elapsed time, circuit depth, gate counts and compiled circuit. Noise parameters are synthetic, not calibrated hardware rates.

## app.py

### Lines 1–14: Imports & page

```python
  1 | """Local Streamlit dashboard. Run: python -m streamlit run app.py"""
  2 | import hashlib
  3 | import json
  4 | import numpy as np
  5 | import pandas as pd
  6 | import plotly.express as px
  7 | import streamlit as st
  8 | from model import load_csv, make_problem, classical, incumbent, metrics, decode, outcome, ising
  9 | from quantum import train, simulate
 10 | 
 11 | st.set_page_config(page_title='QuantumFreight | Shipment Allocation',page_icon='🚚',layout='wide')
 12 | st.title('QuantumFreight')
 13 | st.caption('Shipment allocation intelligence | QAOA • classical MILP • synthetic hardware-noise simulation')
 14 | st.info('Local simulator only. Synthetic demonstration data by default. No QPU, cloud service, API key or quantum advantage claim.')
```

hashlib/JSON build scenario fingerprint; NumPy calculates probability statistics; pandas formats tables; Plotly Express charts; Streamlit renders UI; model imports business functions; quantum imports QAOA execution. Set page config first, then title/caption and simulator-only disclaimer.

### Lines 16–33: Sidebar configuration

```python
 16 | with st.sidebar:
 17 |     st.header('Scenario controls')
 18 |     upload=st.file_uploader('Upload shipment options (CSV)',type=['csv'])
 19 |     st.download_button('Download CSV template',load_csv().to_csv(index=False),'shipment_template.csv','text/csv')
 20 |     carbon=st.number_input('Carbon price ($/tonne CO₂)',0.0,10000.0,100.0,step=25.0)
 21 |     day=st.number_input('Time weight ($/shipment-day)',0.0,10000.0,15.0,step=5.0)
 22 |     st.header('Quantum settings')
 23 |     layers=st.slider('QAOA layers (p)',1,4,2)
 24 |     shots=st.select_slider('Shots per experiment',[256,512,1024,2048,4096],value=1024)
 25 |     restarts=st.slider('Optimizer restarts',1,5,3)
 26 |     maxiter=st.slider('Max objective evaluations / restart',20,200,80,step=20)
 27 |     seed=st.number_input('Random seed',0,999999,42)
 28 |     st.header('Synthetic noise')
 29 |     one=st.slider('1-qubit depolarizing probability (%)',0.0,10.0,0.2,0.1)/100
 30 |     two=st.slider('2-qubit depolarizing probability (%)',0.0,20.0,2.0,0.5)/100
 31 |     readout=st.slider('Readout flip probability (%)',0.0,20.0,1.0,0.5)/100
 32 |     run=st.button('Run optimization',type='primary',use_container_width=True)
 33 |     st.caption('Exact statevector training; ideal/noisy shot sampling with Aer. Noisy model is illustrative, not device-calibrated.')
```

with st.sidebar puts widgets in sidebar. File uploader accepts CSV; template download uses sample converted to CSV. Carbon/day inputs set objective weights. Layers/shots/restarts/maxiter/seed set experiment budgets and reproducibility. Noise sliders use percentages converted to fractions. Button is true on click only; caption explains exact training and synthetic noise.

### Lines 35–49: Validation & preview

```python
 35 | try:
 36 |     data=load_csv(upload); problem=make_problem(data,carbon,day)
 37 | except Exception as exc:
 38 |     st.error(f'Invalid input: {exc}'); st.stop()
 39 | config=[carbon,day,layers,shots,restarts,maxiter,int(seed),one,two,readout]
 40 | key=hashlib.sha256(problem.data.to_csv(index=False).encode()+json.dumps(config).encode()).hexdigest()
 41 | 
 42 | k1,k2,k3,k4=st.columns(4)
 43 | k1.metric('Shipments / model qubits',problem.n)
 44 | k2.metric('Vendor options',len(problem.data))
 45 | k3.metric('Candidate allocations',f'{2**problem.n:,}')
 46 | k4.metric('SLA + capacity feasible',int(problem.feasible.sum()))
 47 | with st.expander('Input: vendor quotes, commitments and dispatch slots',expanded=True):
 48 |     st.dataframe(problem.data,use_container_width=True,hide_index=True)
 49 |     st.caption('Each shipment selects exactly one of A/B. A slot ID represents one globally exclusive bookable dispatch slot. A and B are quotes, not a universal vendor code.')
```

Try to read data and construct business problem; show error and stop invalid inputs. Assemble config list and SHA256 over normalized data + serialized settings; changed inputs cannot accidentally reuse old results. Four columns display shipments/qubits, quotes, 2^n candidates and feasible count; expander shows input table and resource meaning.

### Lines 51–66: Execute & preserve result

```python
 51 | if run:
 52 |     st.session_state.pop('result',None)
 53 |     try:
 54 |         with st.spinner('Solving exact classical benchmark, training QAOA, then sampling ideal and noisy circuits…'):
 55 |             opt,ct=classical(problem)
 56 |             if opt is None:
 57 |                 st.error('No feasible assignment: revise SLA or dispatch slots. No quantum plan will be recommended.'); st.stop()
 58 |             trained=train(problem,layers,restarts,maxiter,int(seed))
 59 |             ideal=simulate(trained['circuit'],shots,int(seed))
 60 |             noisy=simulate(trained['circuit'],shots,int(seed),one,two,readout)
 61 |             st.session_state['result']=(key,opt,ct,trained,ideal,noisy)
 62 |     except Exception as exc:
 63 |         st.error(f'Execution failed: {type(exc).__name__}: {exc}'); st.stop()
 64 | if 'result' not in st.session_state or st.session_state['result'][0]!=key:
 65 |     st.warning('Run optimization for this scenario. Changed inputs invalidate previous results.'); st.stop()
 66 | _,opt,ct,trained,ideal,noisy=st.session_state['result']
```

If run clicked, clear prior result; spinner during independent classical solve, QAOA fitting and both Aer runs. If MILP has no feasible plan display error and stop. Fit QAOA with settings, sample same bound circuit ideal then noisy, store key/results in Streamlit session_state. Exceptions appear with class/message and stop. When rerun, only display if key matches; unpack stored result. Streamlit reruns script on widget interactions.

### Lines 67–79: Benchmark records

```python
 67 | base=incumbent(problem); iout=outcome(problem,ideal['counts'],opt); nout=outcome(problem,noisy['counts'],opt)
 68 | methods=[('Incumbent (all A)',base),('Exact MILP',opt),('Ideal QAOA',iout['best']),('Noisy QAOA',nout['best'])]
 69 | base_m=metrics(problem,base) if base is not None else None
 70 | opt_m=metrics(problem,opt)
 71 | rows=[]
 72 | for label,idx in methods:
 73 |     if idx is None: continue
 74 |     m=metrics(problem,idx)
 75 |     rows.append({'Method':label,'Freight ($)':m['cost'],'CO₂ (kg)':m['co2'],'Shipment-days':m['days'],'SLA (%)':m['sla'],
 76 |                  'Slot conflicts':m['conflicts'],'Weighted score ($)':m['score'],
 77 |                  'Score gap vs exact ($)':max(0,m['score']-opt_m['score']),
 78 |                  'Freight savings vs A ($)':base_m['cost']-m['cost'] if base_m else None})
 79 | comparison=pd.DataFrame(rows)
```

Decode incumbent and summarize actual ideal/noisy counts relative to exact. methods list contains baseline, MILP, ideal QAOA, noisy QAOA. Compute baseline if valid and exact metrics. For each available method skip missing quantum plans, compute KPIs, append row with cash freight, CO2, time, SLA, conflicts, weighted score, nonnegative gap and savings vs baseline if present. Convert to comparison dataframe.

### Lines 81–101: Business tab

```python
 81 | biz,quant,noise,math,commercial=st.tabs(['Business decision','Quantum lab','Noise & benchmark','QUBO / circuit','Commercial value'])
 82 | with biz:
 83 |     st.subheader('Recommended observed quantum allocation')
 84 |     if iout['best'] is None:
 85 |         st.error('No feasible ideal QAOA shot. Exact plan is shown separately; no quantum recommendation.')
 86 |     else:
 87 |         m=metrics(problem,iout['best']); a,b,c,d=st.columns(4)
 88 |         a.metric('Freight spend',f"${m['cost']:,.2f}",f"${base_m['cost']-m['cost']:,.2f} saved" if base_m else None)
 89 |         b.metric('On-time shipments',f"{m['sla']:.0f}%")
 90 |         c.metric('Carbon emissions',f"{m['co2']:,.0f} kg")
 91 |         d.metric('Weighted gap vs exact',f"${max(0,m['score']-opt_m['score']):,.2f}")
 92 |         plan=decode(problem,iout['best']); st.dataframe(plan,hide_index=True,use_container_width=True)
 93 |         st.download_button('Export observed quantum plan',plan.to_csv(index=False),'quantum_plan.csv','text/csv')
 94 |         st.plotly_chart(px.bar(plan,x='destination',y='cost_usd',color='vendor',hover_data=['product','shipment_id'],title='Freight allocation by destination'),use_container_width=True)
 95 |     st.subheader('Independent exact plan')
 96 |     st.dataframe(decode(problem,opt),hide_index=True,use_container_width=True)
 97 |     st.download_button('Export exact plan',decode(problem,opt).to_csv(index=False),'classical_plan.csv','text/csv')
 98 |     st.dataframe(comparison,hide_index=True,use_container_width=True)
 99 |     if base is None: st.caption('All-A incumbent is infeasible; savings comparison is unavailable.')
100 |     st.plotly_chart(px.bar(comparison,x='Method',y='Freight ($)',color='Method',title='Direct freight cost comparison'),use_container_width=True)
101 |     st.plotly_chart(px.bar(comparison,x='Method',y='CO₂ (kg)',color='Method',title='Carbon emissions comparison'),use_container_width=True)
```

Create five tabs. If no feasible ideal QAOA measurement show explicit failure, else calculate metrics and four KPI cards. Display decoded shipment rows, CSV export and destination/vendor chart. Display exact plan separately and its download, comparison table, note if baseline invalid, and bar charts for freight and carbon. No classical plan presented as quantum.

### Lines 102–115: Quantum lab

```python
102 | with quant:
103 |     st.subheader('Hybrid optimization and observed state distribution')
104 |     st.markdown('**H gates → cost phase (RZ/RZZ) → RX mixer → classical COBYLA updates → measure → decode → validate.**')
105 |     a,b,c=st.columns(3); a.metric('Training evaluations',len(trained['history'])); b.metric('Training wall time',f"{trained['seconds']:.3f} s"); c.metric('Compiled circuit depth',ideal['depth'])
106 |     hist=pd.DataFrame(trained['history']); hist['best_so_far']=hist.expected_energy.cummin()
107 |     st.plotly_chart(px.line(hist,x='evaluation',y=['expected_energy','best_so_far'],title='Expected penalized objective (USD-equivalent)'),use_container_width=True)
108 |     bars=[]
109 |     for label,result in [('Ideal',iout),('Noisy',nout)]:
110 |         for k,v in result['counts'].items(): bars.append({'State':format(k,f'0{problem.n}b'),'Run':label,'Count':v,'Feasible':str(bool(problem.feasible[k]))})
111 |     top=pd.DataFrame(bars); order=top.groupby('State').Count.sum().nlargest(16).index
112 |     st.plotly_chart(px.bar(top[top.State.isin(order)],x='State',y='Count',color='Run',barmode='group',hover_data=['Feasible'],title='Top 16 measured bitstrings'),use_container_width=True)
113 |     st.write(f'Exact optimal bitstring: **{opt:0{problem.n}b}**. Qiskit displays q[n−1]…q[0]; q[0] is the rightmost bit.')
114 |     st.dataframe(pd.DataFrame({'Shipment':problem.ids,'Qubit':[f'q{i}' for i in range(problem.n)],'Exact option':['B' if x else 'A' for x in problem.states[opt]]}),hide_index=True)
115 |     st.caption('The most frequent state is not necessarily the cheapest feasible state. Best observed feasible sample is selected.')
```

Show pipeline and three metrics. DataFrame of optimization history; cummin creates best-so-far curve; plot raw and best expected energy. Collect actual counts for both modes, format integers as n-bit strings and label feasibility. Select top 16 by combined counts for readable chart; show grouped bars. Write exact bitstring and map each qubit to exact A/B; explain measured mode vs best feasible candidate.

### Lines 116–125: Noise & benchmark tab

```python
116 | with noise:
117 |     st.subheader('Does the result survive errors?')
118 |     results=pd.DataFrame([{'Method':'Uniform random (theory)','Feasible (%)':100*problem.feasible.mean(),'Optimal (%)':100*np.sum(problem.feasible & np.isclose(problem.energies,problem.energies[opt],rtol=1e-10,atol=1e-7))/len(problem.states)},
119 |         {'Method':'Ideal QAOA','Feasible (%)':100*iout['feasible_rate'],'Optimal (%)':100*iout['optimum_rate']},
120 |         {'Method':'Noisy QAOA','Feasible (%)':100*nout['feasible_rate'],'Optimal (%)':100*nout['optimum_rate']}])
121 |     st.dataframe(results,hide_index=True,use_container_width=True)
122 |     st.plotly_chart(px.bar(results,x='Method',y=['Feasible (%)','Optimal (%)'],barmode='group',title='Feasible and globally optimal measurement probabilities (%)'),use_container_width=True)
123 |     st.dataframe(pd.DataFrame([{'Operation':'Exact MILP','Seconds':ct},{'Operation':'QAOA statevector training','Seconds':trained['seconds']},{'Operation':'Ideal transpilation + sampling','Seconds':ideal['seconds']},{'Operation':'Noisy transpilation + sampling','Seconds':noisy['seconds']}]),hide_index=True)
124 |     st.write(f'Ideal/noisy: {shots:,} shots each. Classical QAOA training uses exact simulated probabilities across {len(trained["history"])} evaluations, not hardware shots.')
125 |     st.warning('No proof of quantum speedup. A small classical MILP is expected to be much faster. Noise is synthetic; physical/logical qubit overhead depends on hardware and error-correction code. Noisy sampling uses ideal-trained angles.')
```

Create table with uniform random theoretical feasibility and optimality versus actual ideal/noisy shot fractions. isclose handles equal objective optima. Display table/bar chart and elapsed times for MILP, QAOA training and two Aer runs. State shots per mode and training evaluations; warning clarifies no speedup, synthetic noise, overhead and ideal-trained angles.

### Lines 126–138: Math & circuit tab

```python
126 | with math:
127 |     st.subheader('Business → QUBO → Ising → Qiskit')
128 |     st.latex(r'x_i\in\{0,1\},\quad x_i=0\Rightarrow A,\ x_i=1\Rightarrow B')
129 |     st.latex(r'C(x)=\sum_i c_i(x_i)+P\sum_i L_i(x_i)+P\sum_{(i,a,j,b)} I_{i,a}I_{j,b}')
130 |     st.latex(r'c_i(a)=\mathrm{freight}+w_C\,\mathrm{CO2kg}/1000+w_D\,\mathrm{days}')
131 |     st.latex(r'x_i=(1-Z_i)/2,\quad H_C=K+\sum_i h_iZ_i+\sum_{i<j}J_{ij}Z_iZ_j')
132 |     offset,h,J=ising(problem); st.write(f'Penalty = ${problem.penalty:,.2f}; Hamiltonian offset = {offset:,.2f}; gate scale = {trained["scale"]:,.2f}.')
133 |     st.dataframe(pd.DataFrame({'Qubit':range(problem.n),'Linear QUBO':problem.linear,'Ising h':h}),hide_index=True)
134 |     st.dataframe(pd.DataFrame([{'i':i,'j':j,'QUBO Qij':v,'Ising Jij':J[i,j]} for (i,j),v in problem.quadratic.items()],columns=['i','j','QUBO Qij','Ising Jij']),hide_index=True)
135 |     st.dataframe(pd.DataFrame({'Layer':range(1,layers+1),'Gamma':trained['angles'][::2],'Beta':trained['angles'][1::2]}),hide_index=True)
136 |     st.code(str(trained['circuit'].draw(output='text',fold=100)),language='text')
137 |     st.write('Transpiled gate counts:',ideal['gates'])
138 |     st.caption('Constant Hamiltonian offset has no effect on measurements; scale normalizes coefficients to improve optimizer conditioning.')
```

Render four LaTeX formulas for binary variables, penalized objective, weighted cost, Ising substitution. Compute and print penalty/offset/scale. Display linear and pair QUBO/Ising coefficients, gamma/beta by layer using slicing [::2] and [1::2], bound circuit ASCII diagram and transpiled gate counts. Explain why global offset and scale are handled separately.

### Lines 139–149: Commercial tab

```python
139 | with commercial:
140 |     st.subheader('Illustrative business case — not a client quote')
141 |     batches=st.number_input('Comparable batches per month',1,100000,100,key='roi_batches')
142 |     fee=st.number_input('Illustrative monthly service fee ($)',0.0,10000000.0,2000.0,key='roi_fee')
143 |     if base_m and iout['best'] is not None:
144 |         savings=base_m['cost']-metrics(problem,iout['best'])['cost']; gross=savings*batches
145 |         a,b,c=st.columns(3); a.metric('Monthly gross scenario savings',f'${gross:,.0f}'); b.metric('Monthly fee assumption',f'${fee:,.0f}'); c.metric('Scenario net after fee',f'${gross-fee:,.0f}')
146 |         st.caption('Assumes every future batch has identical baseline and savings; excludes implementation, taxes, integration and other operating costs. Validate on historical client data.')
147 |     else: st.info('A feasible incumbent and ideal measured plan are required to estimate savings.')
148 |     st.markdown('**Commercial model:** fixed-fee discovery and data assessment → paid benchmark pilot → integration and managed optimization subscription. Keep classical MILP as production fallback; quantum research is an optional evaluation workstream.')
149 |     st.download_button('Export benchmark comparison',comparison.to_csv(index=False),'benchmark.csv','text/csv')
```

Monthly batches and fee widgets are scenario inputs, separate keys. If feasible baseline and observed quantum plan exist compute batch cash savings, multiply by monthly batches, subtract illustrative monthly fee. Display scenario only, not guarantee. Otherwise explain missing inputs. State staged commercial model and export benchmark table.

## reference_check.py

### Lines 1–17: Independent amplitudes

```python
  1 | """Independent NumPy mathematical cross-check; NOT Qiskit, NOT Aer, NOT app fallback."""
  2 | import numpy as np
  3 | from scipy.optimize import minimize
  4 | from model import load_csv, make_problem, ising, classical, metrics
  5 | 
  6 | def amplitudes(p,angles):
  7 |     offset,h,J=ising(p)
  8 |     scale=max(1.,float(np.max(np.abs(h))),max((abs(v) for v in J.values()),default=0.))
  9 |     energies=(p.energies-offset)/scale
 10 |     state=np.ones(2**p.n,dtype=complex)/np.sqrt(2**p.n)
 11 |     indices=np.arange(len(state))
 12 |     for gamma,beta in zip(angles[::2],angles[1::2]):
 13 |         state*=np.exp(-1j*gamma*energies)
 14 |         for i in range(p.n):
 15 |             state=np.cos(beta)*state-1j*np.sin(beta)*state[indices^(1<<i)]
 16 |     return state
 17 | 
```

Imports and ising coefficients match mathematical units. Initialize complex uniform state and list of indices. For each γ/β pair apply cost phase elementwise exp(−iγE). For each bit i mix amplitudes with the amplitude whose index is XOR 2^i, using cosβ and −i sinβ. This is a direct NumPy calculation, not a call to Qiskit and not app fallback. Return state.

### Lines 18–36: Reference optimization

```python
 18 | def main():
 19 |     p=make_problem(load_csv()); opt,_=classical(p); rng=np.random.default_rng(42)
 20 |     offset,h,J=ising(p); scale=max(1.,float(np.max(np.abs(h))),max(map(abs,J.values()),default=0.))
 21 |     best=[float('inf'),None]
 22 |     def objective(x):
 23 |         prob=np.abs(amplitudes(p,x))**2; value=float(prob@((p.energies-offset)/scale))
 24 |         if value<best[0]: best[:]=[value,x.copy()]
 25 |         return value
 26 |     for r in range(3):
 27 |         initial=np.tile([.65,.35],2) if r==0 else rng.uniform(-np.pi,np.pi,4)
 28 |         minimize(objective,initial,method='COBYLA',options={'maxiter':80,'rhobeg':.5,'tol':1e-4})
 29 |     probs=np.abs(amplitudes(p,best[1]))**2
 30 |     print('Independent NumPy QAOA mathematics — NOT Qiskit/Aer execution')
 31 |     print('Exact classical optimum:',format(opt,'06b'),metrics(p,opt))
 32 |     print('Uniform feasible:',p.feasible.mean(),'Uniform optimum:',1/len(probs))
 33 |     print('Reference ideal feasible probability:',probs[p.feasible].sum())
 34 |     print('Reference ideal optimum probability:',probs[np.isclose(p.energies,p.energies[opt],rtol=1e-10,atol=1e-7)&p.feasible].sum())
 35 |     print('Reference angles:',best[1]); print('Probability normalization:',probs.sum())
 36 | if __name__=='__main__': main()
```

Build sample problem/exact optimum, set RNG. Compute normalized objective, track best. Same restart initial values and COBYLA controls as Qiskit train; expectation via amplitude square dot energy. Compute trained probabilities and print known exact baseline, uniform rate, reference feasibility/optimal probability, angles and normalization. main guard means executes only when run directly.

## smoke_demo.py

### Lines 1–20: Terminal integration check

```python
  1 | """Run a real Qiskit/Aer smoke test in a terminal with installed dependencies."""
  2 | from model import load_csv, make_problem, classical, metrics, outcome
  3 | from quantum import train, simulate
  4 | 
  5 | 
  6 | def main():
  7 |     problem=make_problem(load_csv())
  8 |     opt,_=classical(problem)
  9 |     if opt is None: raise RuntimeError('Default scenario infeasible')
 10 |     print('Classical optimum:',metrics(problem,opt))
 11 |     fitted=train(problem)
 12 |     for label,errors in [('Ideal',(0,0,0)),('Synthetic noise',(.002,.02,.01))]:
 13 |         result=simulate(fitted['circuit'],1024,42,*errors)
 14 |         summary=outcome(problem,result['counts'],opt)
 15 |         print(label,'shots:',summary['shots'],'feasible rate:',summary['feasible_rate'],'optimal rate:',summary['optimum_rate'])
 16 |         print('Best observed:',metrics(problem,summary['best']) if summary['best'] is not None else 'No feasible sample')
 17 |         print('Compiled depth:',result['depth'],'gate counts:',result['gates'])
 18 |     print('Qiskit/Aer smoke run complete; no hardware used.')
 19 | 
 20 | if __name__=='__main__': main()
```

Import model and quantum functions; main builds sample and exact benchmark, checks feasible. Train default actual Qiskit circuit. Loop ideal and noisy error tuples, simulate 1024 shots, summarize measured states, print feasible/optimal rate, best plan or no feasible state, depth and gates. main guard runs on command-line execution. No QPU usage.

## tests/test_model.py

### Lines 1–50: Unit tests

```python
  1 | import numpy as np
  2 | import pytest
  3 | from model import load_csv, make_problem, classical, metrics, ising, decode, outcome, bits_to_index
  4 | 
  5 | @pytest.fixture
  6 | def p(): return make_problem(load_csv())
  7 | 
  8 | def test_known_business_result(p):
  9 |     idx,_=classical(p)
 10 |     assert idx==42 and metrics(p,idx)['cost']==3150
 11 |     assert metrics(p,0)['cost']==3890
 12 |     assert metrics(p,idx)['sla']==100 and metrics(p,idx)['conflicts']==0
 13 |     assert p.feasible.sum()==18
 14 | 
 15 | def test_qubo_every_state(p):
 16 |     for idx,bits in enumerate(p.states):
 17 |         m=metrics(p,idx); plan=decode(p,idx)
 18 |         direct=m['score']+p.penalty*(m['conflicts']+sum(plan.days>plan.sla_days))
 19 |         assert np.isclose(direct,p.energies[idx])
 20 |         assert m['feasible']==(m['conflicts']==0 and m['sla']==100)
 21 |         assert bits_to_index(bits)==idx
 22 | 
 23 | def test_ising_every_state(p):
 24 |     k,h,J=ising(p)
 25 |     for idx,bits in enumerate(p.states):
 26 |         z=1-2*bits
 27 |         assert np.isclose(k+h@z+sum(v*z[i]*z[j] for (i,j),v in J.items()),p.energies[idx])
 28 | 
 29 | def test_penalty_exact_and_independent_solver(p):
 30 |     idx,_=classical(p)
 31 |     assert p.feasible[np.argmin(p.energies)]
 32 |     assert np.isclose(p.energies[idx],p.energies.min())
 33 | 
 34 | def test_invalid_shots_not_repaired(p):
 35 |     bad=int(np.flatnonzero(~p.feasible)[0]); counts={format(bad,'06b'):90,'101010':10}
 36 |     out=outcome(p,counts,42)
 37 |     assert out['best']==42 and out['feasible_rate']==.1 and out['optimum_rate']==.1
 38 |     assert outcome(p,{format(bad,'06b'):100},42)['best'] is None
 39 | 
 40 | def test_invalid_input():
 41 |     with pytest.raises(ValueError): make_problem(load_csv().iloc[:-1])
 42 | 
 43 | def test_no_feasible_plan():
 44 |     df=load_csv(); df['days']=99; p=make_problem(df)
 45 |     assert classical(p)[0] is None and not p.feasible.any()
 46 | 
 47 | def test_shared_slots_across_a_and_b():
 48 |     df=load_csv(); df.loc[(df.shipment_id=='S01')&(df.option=='A'),'slot']='ECO-S1'
 49 |     p=make_problem(df); idx,_=classical(p)
 50 |     assert p.feasible[idx] and np.isclose(p.energies[idx],p.energies.min())
```

pytest fixture returns default model. Known business result tests 42/$3150, baseline and feasibility. Loop all 64 states, compare direct penalty cost and mask to QUBO; verify bit-index order. Compare Ising energy for all states with QUBO. Verify exact solver equals minimum QUBO and penalty prevents infeasible minimum. Invalid shot test confirms invalid states never repaired. Missing row raises ValueError. No feasible dataset returns None. Mixed A/B conflict test verifies generalized indicator handling.

## tests/test_quantum.py

### Lines 1–28: Quantum integration tests

```python
  1 | import numpy as np
  2 | import pytest
  3 | pytest.importorskip('qiskit'); pytest.importorskip('qiskit_aer')
  4 | from qiskit.quantum_info import Statevector
  5 | from qiskit import QuantumCircuit
  6 | from model import load_csv, make_problem, classical, outcome
  7 | from quantum import build_ansatz, train, simulate
  8 | from reference_check import amplitudes
  9 | 
 10 | def test_gates_match_independent_math():
 11 |     p=make_problem(load_csv()); qc,theta,offset,scale=build_ansatz(p,2)
 12 |     x=np.array([.7,.3,.2,.9]); circuit=qc.assign_parameters(dict(zip(theta,x)))
 13 |     actual=Statevector.from_instruction(circuit).probabilities()
 14 |     expected=np.abs(amplitudes(p,x))**2
 15 |     assert np.allclose(actual,expected,atol=1e-9)
 16 | 
 17 | def test_measurement_endianness():
 18 |     qc=QuantumCircuit(6); qc.x([1,3,5]); r=simulate(qc,32)
 19 |     assert r['counts']=={'101010':32}
 20 | 
 21 | def test_train_and_noise():
 22 |     p=make_problem(load_csv()); opt,_=classical(p)
 23 |     t=train(p,1,1,30,42)
 24 |     assert len(t['history'])>0 and np.isfinite(t['expectation'])
 25 |     for noise in [(0.,0.,0.),(.002,.02,.01)]:
 26 |         r=simulate(t['circuit'],256,42,*noise); o=outcome(p,r['counts'],opt)
 27 |         assert sum(r['counts'].values())==256 and 0<=o['optimum_rate']<=o['feasible_rate']<=1
 28 |         if o['best'] is not None: assert p.feasible[o['best']]
```

importorskip skips tests only if required packages absent. Test symbolic circuit at fixed angles against separate NumPy direct math probabilities. Test known X-gate pattern q1,q3,q5 is measured 101010 in Aer. Train a small circuit and sample ideal and synthetic noise; ensure shots sum to 256, rates valid and selected sample feasible. Run these after installing actual packages.

## Non-Python files
- requirements.txt: each line is a dependency range. Qiskit SDK = circuits; Aer = simulator; Streamlit = UI; NumPy = numerical arrays; SciPy = classical MILP and COBYLA; pandas = input/table; Plotly = interactive charts; pytest = tests. Ranges allow compatible minor versions; not a fully locked environment.
- data/shipments.csv: header defines schema; each shipment has A/B rows. shipment_id groups decisions, product/origin/destination identify shipment, sla_days is maximum delivery time, option maps bit, vendor identifies carrier, slot identifies exclusive capacity, cost_usd direct freight, days quoted delivery, co2_kg estimated emissions. S01/S02 B share SWIFT-W1; S03/S04 B share ECO-S1; S05/S06 B share NORTH-N1; S05/B is late. All figures are synthetic.
- .streamlit/config.toml: server.address binds local loopback only, maxUploadSize limits upload to 2 MB, gatherUsageStats disables Streamlit telemetry, theme colors style UI.
- README and DEMO_GUIDE: setup, evidence, technical and business explanation; VALIDATION logs checks and blockers. Executive deck is a presentation, not an executable.