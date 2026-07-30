# HRP Transfer Lab — High-Level Specification

**Status:** Initial technical specification v0.1
**Owner:** HRP Lab Ltd
**Repository:** `hrp-transfer-lab`
**Positioning:** An AI-augmented computational laboratory for intervention, measurement and transfer-protocol engineering.

---

## 1. Purpose

The HRP Transfer Lab develops and progressively tests cognitive, affective and behavioural intervention protocols.

Its role is to connect:

```text
pathway or functional need
→ candidate mechanism
→ formal intervention model
→ synthetic experiments
→ prospective human testing
→ transfer evaluation
→ model revision
→ validated protocol
```

The lab should not begin from an unrestricted search through possible interventions. It begins with explicit theoretical priors, generates competing models, tests their implications and revises the model architecture when predictions fail.

The HRP Capability Model places this work primarily within:

* intervention discovery and prioritisation;
* transfer-protocol engineering;
* measurement and psychometric engineering;
* prospective validation;
* digital implementation;
* governance and IP stewardship.

---

## 2. Core scientific proposition

The Transfer Lab treats the **Adaptive Predictive Control Intervention Framework** as an a priori, factorised intervention hypothesis space.

APC supplies the initial coordinates:

### Cognitive levels

```text
Attention Control

Structured Working Memory
├─ Relational Memory
└─ Binding Memory

Predictive Inference
├─ Path Prediction
└─ Explicit Reasoning
```

### Intervention modes

```text
SIGNAL
Recover the relevant representation.

EVIDENCE
Infer and update from accumulating information.

PREDICTIVE CALIBRATION
Estimate how strongly the current model should be trusted.

COMMIT
Act at a context-sensitive threshold.
```

These dimensions specify candidate intervention targets; they do not establish that every domain uses every cell or that all constructs are empirically separable.

The conceptual role of APC is therefore:

> **A structured prior over the intervention state–action space.**

---

## 3. Transfer architecture

The Trident-G Far Transfer Protocol specifies how candidate changes are tested for portability.

### Horizontal transfer

Change the surface while preserving the intended operation:

```text
stabilise
→ add foils
→ perturb wrapper
→ measure first-contact dip
→ recover
→ return to base
→ mix progressively
→ test a held-out combination
→ re-check after delay
```

### Vertical transfer

Preserve the deeper adaptive policy while changing what the participant must do with the information:

```text
extract the signal
→ hold the relation
→ preserve the binding
→ predict the path
→ reason explicitly
→ act in context
```

### Niche transfer

Test whether the operation activates under meaningful real-world or simulated cues.

### Delayed transfer

Require fresh evidence after time has passed rather than treating same-session success as consolidation.

The central distinction is:

```text
local capacity
≠ transfer
≠ functional outcome
≠ independent benchmark
```

---

## 4. Core state–action model

A participant’s candidate latent state can be represented as:

```text
State =
cognitive level
× APC mode
× active mechanism
× represented structure
× context
× transfer status
× implementation state
```

A minimal formal state might include:

| State component           | Examples                                               |
| ------------------------- | ------------------------------------------------------ |
| **Cognitive level**       | Attention, relation, binding, path, reasoning          |
| **Control mode**          | Signal, evidence, calibration, commitment              |
| **Mechanism state**       | Learning rate, prior strength, threshold, capacity     |
| **Graph structure**       | Chain, transformation, constraint, probabilistic path  |
| **Context**               | Domain, task, readiness, social or service environment |
| **Transfer status**       | Wrapper-bound, perturbed, recovering, mixed, delayed   |
| **Implementation status** | Engaged, fatigued, non-adherent, inaccessible          |

An intervention action can be represented as:

```text
Action =
component
× dosage
× difficulty
× wrapper
× foil
× feedback
× timing
× routing
```

The principal computational question is:

```text
Given this participant state,
what outcome is predicted under this intervention action,
compared with credible alternatives?
```

---

## 5. Core system components

| Component                                   | Purpose                                                                            | Minimum v0 implementation                    |
| ------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- |
| **1. Domain and Opportunity Specification** | Defines the population, pathway need, mechanisms, outcomes and constraints         | Versioned YAML specification                 |
| **2. APC State-Space Model**                | Represents candidate cognitive levels, modes, bottlenecks and intervention actions | Typed Python models                          |
| **3. Intervention Transmission Registry**   | Stores uncertain mechanism-to-outcome expectations                                 | Local YAML/JSON registry with evidence tiers |
| **4. Synthetic Participant Engine**         | Generates parameterised response profiles                                          | Reproducible stochastic Python simulation    |
| **5. Protocol Engine**                      | Applies intervention components and adaptive rules                                 | Deterministic protocol state machine         |
| **6. Counterfactual Service**               | Compares intervention, control and alternative-mechanism trajectories              | Parallel simulation conditions               |
| **7. Transfer Engine**                      | Implements horizontal, vertical, niche and delayed tests                           | Transfer schedules and metrics               |
| **8. Shadow Delivery Simulator**            | Models adherence, dropout, access and implementation degradation                   | Simple probability and process model         |
| **9. Experiment Runner**                    | Runs cohorts, conditions, replications and sensitivity analyses                    | Command-line experiment runner               |
| **10. Measurement and Scoring**             | Computes capacity, mechanism, transfer and functional measures separately          | Versioned metric functions                   |
| **11. Provenance Layer**                    | Records exactly what generated each result                                         | Immutable run manifests and hashes           |
| **12. Validation Interface**                | Compares sealed synthetic predictions with human outcomes                          | Prediction and outcome record schemas        |

---

## 6. Intervention Transmission Registry

The registry should store candidate effect distributions indexed by:

```text
population
× mechanism
× intervention component
× delivery context
× outcome
× follow-up horizon
```

A registry entry should include:

```yaml
population: adults_awaiting_adhd_assessment
mechanism: task_initiation_threshold
component: bounded_initiation_cue
delivery_context: self_guided_digital
outcome: task_started_within_10_minutes
horizon: seven_days

prior:
  distribution: normal
  mean: 0.20
  sd: 0.15

evidence_tier: principled_extension
identification_quality: 0.40
measurement_reliability: 0.70
protocol_version: "0.1.0"
```

Initial values can be deliberately weak and uncertain. The purpose is to make assumptions visible, not to manufacture precision.

Possible evidence tiers:

```text
published_anchor
adapted_published_model
principled_extension
synthetic_only
internally_calibrated
pilot_supported
controlled_validation
deployment_validated
```

---

## 7. Synthetic Participant Engine

A synthetic participant is a parameterised response-generating model, not a simulated patient whose behaviour should be treated as empirical evidence.

Minimum participant parameters should include:

| Parameter family   | Candidate variables                                         |
| ------------------ | ----------------------------------------------------------- |
| **Representation** | Signal sensitivity, distractor capture, relational capacity |
| **Memory**         | Maintenance capacity, binding stability, decay              |
| **Learning**       | Learning rate, temporal weighting, change-point sensitivity |
| **Calibration**    | Prior strength, uncertainty, context hysteresis             |
| **Commitment**     | Decision threshold, premature closure, excess checking      |
| **Transfer**       | Wrapper cost, recovery speed, delayed decay                 |
| **Engagement**     | Adherence, fatigue, dropout probability                     |
| **Implementation** | Access friction, session completion, practitioner fidelity  |
| **Functioning**    | Activity, task initiation, avoidance or study behaviour     |

The engine must support:

```text
individual profiles
parameter distributions
synthetic cohorts
fixed random seeds
sensitivity analysis
parameter recovery studies
```

---

## 8. Counterfactual Service

Every candidate protocol should be compared with plausible alternatives.

Minimum counterfactuals include:

| Condition                         | Question                                                      |
| --------------------------------- | ------------------------------------------------------------- |
| **No intervention**               | What trajectory would be expected without support?            |
| **Non-specific engagement**       | Could attention, expectancy or contact explain the result?    |
| **Non-adaptive intervention**     | Does adaptation add value beyond equal exposure?              |
| **Single-component intervention** | Which component is responsible for change?                    |
| **No transfer engineering**       | Does wrapper and delayed testing improve portability?         |
| **Alternative mechanism**         | Could a different causal account explain the same outcome?    |
| **Implementation degradation**    | Does the effect survive missed sessions and reduced fidelity? |

The service should expose where conclusions depend heavily on one counterfactual assumption.

---

## 9. Shadow Delivery Simulator

The lab should model both ideal intervention effects and real delivery constraints.

```text
ideal protocol effect
× access
× adherence
× engagement
× fidelity
× accessibility
× service capacity
=
expected delivered effect
```

Initial delivery variables might include:

```text
probability of starting
session completion probability
dropout hazard
missed-session rate
device failure
practitioner variation
routing errors
service delay
contamination
```

This prevents the lab from confusing theoretical efficacy with obtainable service value.

---

## 10. Experiment lifecycle

```text
1. Define the pathway or functional problem.

2. Specify the target population and outcomes.

3. Select relevant APC cells.

4. State the candidate bottleneck.

5. Define at least one competing model.

6. Encode priors and evidence quality.

7. Generate synthetic participants.

8. Run candidate and counterfactual protocols.

9. Test sensitivity to participant and delivery assumptions.

10. Seal prospective predictions.

11. Collect dense human pilot data.

12. Compare predictions with outcomes.

13. Update parameters, model structure or both.

14. Run horizontal, vertical, niche and delayed tests.

15. Bank, revise or retire the protocol version.
```

The lab’s development spiral is:

```text
prior model
→ synthetic prediction
→ prospective discrepancy
→ posterior update
→ revised intervention
→ stronger next test
```

---

## 11. Outputs

The lab should produce distinct output classes.

### Scientific outputs

```text
mechanism models
participant models
protocol specifications
counterfactual comparisons
parameter sensitivity reports
model-comparison reports
sealed predictions
```

### Intervention outputs

```text
adaptive controllers
component sequences
dosage schedules
transfer ladders
wrapper schedules
functional-transfer tasks
delayed re-check schedules
```

### Measurement outputs

```text
task measures
capacity models
error signatures
confidence labels
transfer measures
functional outcomes
```

### Governance outputs

```text
model cards
protocol cards
claims boundaries
risk registers
evidence-tier records
provenance manifests
publication and IP decisions
```

---

## 12. Scientific boundaries

The Transfer Lab must not treat:

```text
synthetic efficacy
as human efficacy

task improvement
as functional transfer

wrapper recovery
as proof of general intelligence

a bottleneck score
as a diagnosis

an AI-generated protocol
as validated intervention content
```

Synthetic experiments are used to:

```text
formalise assumptions
derive predictions
identify weak designs
compare candidate mechanisms
reduce the human experimental search space
```

Human evidence remains necessary for:

```text
efficacy
safety
acceptability
measurement validity
functional transfer
implementation value
```

---

# Minimum GitHub Repository

## 13. Recommended repository strategy

Create a **private repository**:

```text
hrp-transfer-lab
```

The initial repository should contain:

* the scientific specification;
* typed configuration schemas;
* one synthetic participant engine;
* one counterfactual runner;
* one transfer metric implementation;
* one toy demonstrator;
* reproducibility and provenance tests.

It should not initially contain:

```text
a web application
an agent swarm
a full data warehouse
participant-identifiable data
a production clinical system
a large language model fine-tuning pipeline
```

---

## 14. Minimal repository tree

```text
hrp-transfer-lab/
│
├── README.md
├── LICENSE.md
├── pyproject.toml
├── uv.lock
├── .gitignore
├── .env.example
├── Makefile
│
├── docs/
│   ├── architecture.md
│   ├── scientific-basis.md
│   ├── validation-roadmap.md
│   └── governance.md
│
├── configs/
│   ├── evidence-tiers.yaml
│   └── domains/
│       └── toy-domain.yaml
│
├── schemas/
│   ├── domain.schema.json
│   ├── participant.schema.json
│   ├── protocol.schema.json
│   └── experiment.schema.json
│
├── src/
│   └── hrp_transfer_lab/
│       ├── __init__.py
│       ├── specs.py
│       ├── registries.py
│       ├── simulation.py
│       ├── counterfactuals.py
│       ├── transfer.py
│       ├── experiments.py
│       ├── provenance.py
│       └── cli.py
│
├── examples/
│   └── toy_apc_demo/
│       ├── domain.yaml
│       ├── participants.yaml
│       ├── protocol.yaml
│       ├── experiment.yaml
│       └── run.py
│
├── tests/
│   ├── test_specs.py
│   ├── test_simulation.py
│   ├── test_counterfactuals.py
│   ├── test_transfer.py
│   └── test_reproducibility.py
│
├── data/
│   ├── README.md
│   └── synthetic/
│       └── .gitkeep
│
├── outputs/
│   └── .gitkeep
│
└── .github/
    └── workflows/
        └── ci.yml
```

---

## 15. Responsibility of each source module

| Module               | Responsibility                                                       |
| -------------------- | -------------------------------------------------------------------- |
| `specs.py`           | Pydantic models for domains, participants, protocols and experiments |
| `registries.py`      | Intervention, evidence and measurement registries                    |
| `simulation.py`      | Synthetic participant and intervention-response simulation           |
| `counterfactuals.py` | Control conditions and alternative trajectories                      |
| `transfer.py`        | Horizontal, vertical, niche and delayed transfer calculations        |
| `experiments.py`     | Cohort generation, condition assignment and experiment execution     |
| `provenance.py`      | Seeds, timestamps, hashes, environment and Git commit capture        |
| `cli.py`             | Commands for validation, simulation and report generation            |

Do not split these files into many subpackages until one becomes difficult to maintain.

---

## 16. Core specification objects

The first implementation should define these typed objects:

```text
DomainSpec
OpportunitySpec
MechanismSpec
ParticipantSpec
ProtocolSpec
TransferTestSpec
ExperimentSpec
EvidenceRecord
PredictionRecord
OutcomeRecord
RunManifest
```

### Example experiment command

```bash
uv run hrp-lab validate examples/toy_apc_demo/experiment.yaml
uv run hrp-lab simulate examples/toy_apc_demo/experiment.yaml
uv run hrp-lab report outputs/<run-id>
```

---

# Technical Requirements

## 17. Minimum local development environment

### Accounts and applications

```text
GitHub account
private GitHub repository
Git
VS Code
Python extension for VS Code
GitHub or Codex/Claude coding assistant, if used
```

### Operating environment

Recommended:

```text
Windows 11
+ WSL2
+ current Ubuntu LTS
```

Native Windows Python is also workable, but WSL2 will produce a more consistent scientific-Python and Docker environment.

### Hardware

Minimum:

```text
4-core CPU
8 GB RAM
5 GB free disk space
```

Recommended:

```text
8-core CPU
16 GB RAM
10–20 GB free disk space
```

No GPU is required for the initial repository.

Bayesian models with large synthetic cohorts may benefit from 32 GB RAM or cloud compute later.

---

## 18. Core software stack

### Language and package management

```text
Python 3.12
uv for environments, dependencies and locking
```

### Core runtime packages

```text
pydantic
PyYAML
numpy
pandas
scipy
statsmodels
networkx
simpy
duckdb
pyarrow
typer
rich
```

Their initial roles are:

| Package       | Role                                                |
| ------------- | --------------------------------------------------- |
| `pydantic`    | Typed specifications and validation                 |
| `PyYAML`      | Human-readable domain and experiment configurations |
| `numpy`       | Numerical simulation                                |
| `pandas`      | Tabular analysis                                    |
| `scipy`       | Probability distributions and optimisation          |
| `statsmodels` | Classical statistical modelling                     |
| `networkx`    | Relational and successor-graph structures           |
| `simpy`       | Delivery, adherence and pathway-process simulation  |
| `duckdb`      | Local analytical database                           |
| `pyarrow`     | Parquet storage                                     |
| `typer`       | Command-line interface                              |
| `rich`        | Readable command-line output                        |

### Development packages

```text
pytest
pytest-cov
hypothesis
ruff
mypy
pre-commit
```

### Notebook and reporting extras

```text
jupyterlab
matplotlib
seaborn or plotly
```

For repository-generated figures, standardised plotting conventions should be documented before publication.

### Optional Bayesian extras

```text
pymc
arviz
```

These should initially be optional dependencies rather than part of the minimum installation.

### Optional machine-learning extras

```text
scikit-learn
```

Machine learning should be used for residual heterogeneity, model comparison or exploratory clustering—not as a replacement for the explicit mechanistic model.

---

## 19. Storage requirements

The v0 repository does not require a cloud database.

Use:

```text
YAML / JSON
for specifications and registries

Parquet
for simulation and trial outputs

DuckDB
for local querying and analysis
```

Later infrastructure may add:

```text
PostgreSQL or Supabase
object storage
experiment tracking
container orchestration
partner-facing APIs
```

Do not add these until the local experiment model is stable.

---

## 20. Reproducibility requirements

Every run should record:

```text
run ID
timestamp
Git commit
configuration hash
model version
protocol version
evidence-registry version
random seed
Python version
package-lock hash
input-data hashes
```

The run should create:

```text
outputs/<run-id>/
├── manifest.json
├── predictions.parquet
├── outcomes.parquet
├── metrics.json
└── report.md
```

A run using the same:

```text
code
configuration
seed
and inputs
```

should reproduce the same synthetic output.

---

## 21. Data and governance requirements

The repository must contain only:

```text
synthetic data
publicly shareable example data
fully anonymised approved research data
```

It must never contain:

```text
names
email addresses
participant IDs linked to identity
medical records
raw identifiable health data
credentials
API keys
```

Use:

```text
.env
for secrets

.env.example
for documented variable names

.gitignore
to exclude local data, secrets and outputs
```

For future human studies, maintain separate controlled storage and document:

```text
ethics approval
consent
data controller
retention period
access permissions
de-identification
deletion and export procedures
```

---

## 22. GitHub requirements

Minimum repository controls:

```text
private visibility
protected main branch
pull requests for changes to main
continuous-integration tests
dependency lock file
tagged protocol releases
issue templates for model and protocol changes
```

Use semantic versioning:

```text
0.1.0
initial synthetic framework

0.2.0
first domain implementation

0.3.0
first sealed predictions

1.0.0
first prospectively calibrated protocol architecture
```

Protocol and measurement-model versions should be immutable once used to generate a formal prediction or human-study result.

---

# Initial Build Sequence

## 23. Phase 0 — Repository foundation

Build:

```text
typed specification objects
YAML validation
run manifests
basic CLI
continuous integration
```

Acceptance test:

> A configuration can be validated and produces a deterministic run manifest.

---

## 24. Phase 1 — Toy APC simulation

Implement one deliberately simple domain-neutral experiment.

Example:

```text
Mechanism:
overly high commitment threshold

Intervention:
bounded evidence sampling with a stopping cue

Control:
equal-duration information exposure without stopping support

Outcomes:
accuracy
samples taken
late decisions
functional proxy
```

Acceptance tests:

```text
the intervention changes the intended parameter
the control does not directly change it
the same seed reproduces the cohort
alternative mechanisms produce distinguishable predictions
```

---

## 25. Phase 2 — Transfer demonstrator

Add:

```text
Wrapper A
Wrapper B
first-contact transfer cost
recovery
return to base
mixed-wrapper test
delayed synthetic re-check
```

Acceptance test:

> A participant can improve locally but fail the transfer gate.

This is essential: the system must not treat all training gains as portable.

---

## 26. Phase 3 — Delivery and counterfactual stress test

Add:

```text
adherence variation
dropout
implementation fidelity
service delay
alternative mechanism
no-intervention trajectory
```

Acceptance test:

> A theoretically effective protocol can fail under realistic delivery conditions.

---

## 27. Phase 4 — First real domain

The best initial domain implementation should be selected using:

```text
scientific importance
data availability
measurement tractability
ethical simplicity
partner relevance
time to prospective pilot
```

A small exam- or mathematics-anxiety demonstrator may be easier technically and ethically than beginning with chronic pain.

Chronic pain remains the stronger full programme for demonstrating the complete mechanism–intervention–function pipeline.

---

# Definition of Done for v0.1

The first repository version is complete when it can:

```text
1. Load and validate a domain specification.

2. Represent APC levels and intervention modes.

3. Define at least two competing mechanism models.

4. Generate a reproducible synthetic cohort.

5. Run intervention and control conditions.

6. Generate at least one counterfactual trajectory.

7. Compute local and transfer outcomes separately.

8. Model basic adherence and dropout.

9. Save an immutable run manifest.

10. Reproduce the run from its configuration and seed.

11. Pass automated tests in GitHub Actions.

12. Export a readable Markdown report.
```

The minimum scientific demonstration should show:

```text
local improvement
without transfer

versus

local improvement
with wrapper recovery and delayed survival
```

That contrast expresses the defining purpose of the HRP Transfer Lab.

---

# Final system compression

```text
APC
defines the intervention coordinates.

Trident-G
defines the transfer trajectories and evidence gates.

The Intervention Transmission Registry
encodes prior mechanism knowledge.

Synthetic participants
instantiate competing response models.

Counterfactuals
test whether alternative explanations remain plausible.

The Shadow Delivery Simulator
tests whether ideal effects survive implementation.

Prospective human studies
identify which models and transitions are real.

The Gf → Gc → Gf spiral
updates the intervention architecture over successive cycles.
```

The initial repository should therefore be a **reproducible scientific modelling and experiment-design environment**, not yet a production intervention platform.
