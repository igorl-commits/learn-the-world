# Curated mastery paths

Each path has three tiers: **Foundations → Intermediate → Applied Mastery**. Each bullet is one lesson-sized unit. Teach them in order unless the user asks to skip ahead. Reviews follow the spaced-repetition ladder in `spaced-repetition.md`.

All paths are for learning concepts. They do not replace certified training, licensed supervision, or professional qualification.

## 1. Electrician

### Tier 1 — Foundations
1. Electrical safety basics: shock hazards, PPE, and lock-out/tag-out (LOTO) steps.
2. Voltage, current, resistance, and power: Ohm's law with worked examples.
3. Series and parallel circuits; Kirchhoff's voltage and current laws.
4. DC versus AC: frequency, RMS values, and why AC won for distribution.
5. Conductors, insulation, wire gauges, and ampacity.

### Tier 2 — Intermediate
1. Three-phase power: wye and delta, line versus phase values.
2. Residential wiring: circuits, outlets, switches, and cable types.
3. Commercial wiring basics: panels, conduits, and circuit identification.
4. Electrical codes: how codes are organized and how to read a code requirement (local code always governs).
5. Overcurrent protection: breakers, fuses, and trip curves.
6. Grounding and bonding: purpose, electrodes, and equipment grounding.
7. GFCI and AFCI protection: how they detect faults and where they are required.

### Tier 3 — Applied Mastery
1. Load calculation: demand factors and sizing a service.
2. Reading electrical drawings, symbols, and panel schedules.
3. Systematic troubleshooting: meters, test sequence, and fault isolation.
4. Motors and controls: starters, relays, and basic control circuits.
5. Solar PV integration: inverters, disconnects, and interconnection concepts.
6. EV charger installation concepts: load management and circuit sizing.
7. Capstone: plan and review a small residential or light-commercial installation on paper.

## 2. Surgeon (Medical Foundations)

> Educational and conceptual only. This path teaches background knowledge and reasoning. It is **not** clinical training, and it does not qualify anyone to perform procedures or give medical care.

### Tier 1 — Foundations
1. Anatomical language: planes, directions, and body regions.
2. Cardiovascular and respiratory physiology.
3. Nervous, digestive, renal, and endocrine systems overview.
4. Infection, inflammation, and wound healing.
5. Aseptic technique and the sterile field: principles and why each step exists.

### Tier 2 — Intermediate
1. Hemodynamics: blood pressure, cardiac output, and perfusion.
2. Shock: hypovolemic, cardiogenic, distributive, and obstructive types.
3. Surgical instruments: categories, names, and uses.
4. Suturing concepts: suture materials, needle types, and knot principles.
5. Perioperative care: pre-operative assessment, anesthesia concepts, and post-operative monitoring.
6. Fluids, electrolytes, and blood products: core concepts.

### Tier 3 — Applied Mastery
1. Trauma triage: primary survey (ABCDE) as a reasoning framework.
2. Medical imaging basics: X-ray, CT, MRI, and ultrasound, and what each shows best.
3. Evidence-based clinical reasoning: sensitivity, specificity, and interpreting studies.
4. Surgical safety checklists and team communication.
5. Ethics and informed consent: core principles.
6. Capstone: discuss a published case study using structured clinical reasoning.

## 3. Astronaut (Spaceflight Engineering)

### Tier 1 — Foundations
1. Gravity, orbits, and Kepler's laws.
2. The rocket equation and delta-v budgets.
3. Orbital maneuvers: Hohmann transfers, plane changes, and rendezvous basics.
4. Rocket propulsion: thrust, specific impulse, and propellant types.

### Tier 2 — Intermediate
1. Launch vehicles and staging.
2. Spacecraft subsystems overview: power, thermal, communications, and structure.
3. Life support (ECLSS): air, water, waste, and thermal control.
4. Human physiology in microgravity: fluids, bones, muscles, and the vestibular system.
5. Radiation in space and shielding concepts.

### Tier 3 — Applied Mastery
1. EVA and spacesuit systems: pressure, cooling, oxygen, and mobility.
2. Navigation, guidance, and control: sensors, attitude control, and docking.
3. Re-entry and landing: heating, trajectories, and parachutes.
4. Mission operations: flight rules, timelines, and ground control roles.
5. Anomaly handling: fault detection, checklists, and crew decision-making.
6. Capstone: design a mission profile with a delta-v budget and contingency plan.

## 4. AI & Systems Engineering

### Tier 1 — Foundations
1. Linear algebra intuition: vectors, matrices, and projections.
2. Probability intuition: distributions, Bayes' rule, and uncertainty.
3. Neural network basics: layers, loss functions, and gradient descent.
4. Systems basics: latency, throughput, and bottlenecks.

### Tier 2 — Intermediate
1. Transformers and attention: queries, keys, values, and why attention works.
2. Tokenization, embeddings, and context windows.
3. Training at scale: data, compute, and parallelism.
4. Distributed systems: replication, partitioning, and failure modes.
5. Consensus: leader election, quorums, Raft and Paxos concepts.

### Tier 3 — Applied Mastery
1. Inference optimization: quantization, batching, caching, and KV cache.
2. Serving architectures: routing, autoscaling, and cost trade-offs.
3. Evals and reliability: benchmarks, regression tests, and monitoring.
4. Security: prompt injection, data leakage, and supply-chain risks.
5. Alignment: objectives, reward hacking, and oversight methods.
6. Capstone: design and evaluate an AI system end to end.

## 5. Personal Finance & Economics

### Tier 1 — Foundations
1. Budgeting, cash flow, and emergency funds.
2. Compounding: how time and rate change outcomes.
3. Inflation and purchasing power.
4. Debt: interest, amortization, and good versus costly debt.

### Tier 2 — Intermediate
1. Investing basics: stocks, bonds, funds, and index investing.
2. Tax-advantaged investing: how tax-sheltered accounts work (rules differ by country).
3. Risk and return; diversification.
4. Asset allocation and rebalancing.
5. Reading financial statements: income statement, balance sheet, and cash flow.

### Tier 3 — Applied Mastery
1. Macroeconomics: GDP, inflation measures, and business cycles.
2. Interest rates and central banks: how policy reaches households and markets.
3. Behavioral finance: biases, loss aversion, and decision rules.
4. Retirement and long-term planning concepts.
5. Capstone: build a written personal financial plan and review its assumptions.

This path is general education, not personal financial advice.

## 6. Build Your Own Path

Use this template to generate a 3-tier syllabus for any domain.

1. Ask the user for the domain, their current level, and their goal.
2. List 15–25 lesson-sized units for the domain.
3. Sort them into tiers:
   - **Foundations (about 30%):** vocabulary, core principles, and safety basics.
   - **Intermediate (about 40%):** methods, tools, and standard techniques.
   - **Applied Mastery (about 30%):** real scenarios, troubleshooting, and a capstone project.
4. Order units so each one depends only on earlier units.
5. Add a capstone to the last tier.
6. Show the outline to the user in a compact list and adjust it on request.
7. Save the result under `paths` in the state file with `"custom": true`.

Template:

```markdown
## <Domain name>

### Tier 1 — Foundations
1. ...

### Tier 2 — Intermediate
1. ...

### Tier 3 — Applied Mastery
1. ...
<n>. Capstone: ...
```
