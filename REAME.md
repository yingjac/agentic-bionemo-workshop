# Agentic AI for Drug Discovery/Neuroscience

**August 21, 2026. TSfN hands-on workshop tutorial**

In this workshop, you will give short scientific requests to Codex or another coding agent. The agent will use skills from the NVIDIA BioNeMo Agent Toolkit, select suitable workflow parameters, call hosted inference endpoints on [build.nvidia.com](https://build.nvidia.com), and organize the results.

You will:

1. Curate and screen a small FDA-approved compound library against BACE1.
2. Generate analogues of caffeine.
3. Design protein binders against BACE1.
4. (demo only) Run germline variant calling on a human whole-genome sequencing sample.

## Prerequisite

- **Codex or your preferred coding agent**, with permission to use a terminal and create files in the workshop folder.
- A modern web browser and internet connection.

## 0. Setup

### 0.1 Create an NVIDIA account and API key

1. Open [build.nvidia.com](https://build.nvidia.com).
2. Select **Log In**. Sign in with an NVIDIA account or follow the registration flow to create one.
3. After signing in, select **Get API Key**. You can also open the [API-key page](https://build.nvidia.com/explore/discover?api-key=true) directly.
4. Generate and copy the API key.
5. Attach the key securely when submitting the setup prompt below.

### 0.2 Install the NVIDIA BioNeMo Agent Toolkit by prompting

Open Codex or your preferred coding agent in the workshop folder. Attach the NVIDIA API key and paste this prompt:

```text
Install the NVIDIA BioNeMo Agent Toolkit by following the current instructions in this official repository:
https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit

Install it for the coding agent I am currently using and configure the attached NVIDIA API key for this workshop session. 

Verify access to the NVIDIA-hosted inference endpoints and confirm that the skills needed for molecular generation, molecular docking, structure prediction, protein binder design, and genomic analysis are available.
```

Allow the agent to run the installation and configuration commands. Restart the coding agent if instructed, then reopen the workshop folder.

## 1. Screen FDA-approved drugs against BACE1

### Use case

Drug repurposing screens can prioritize known compounds for a new biological target. BACE1 is a molecular target for reducing amyloid-beta production in Alzheimer's disease. In this activity, the agent first creates a small, manageable screening library and then docks it against BACE1.

### NVIDIA resources

- **NVIDIA BioNeMo Agent Toolkit** for workflow planning, preparation, and result organization.
- **DiffDock NIM** for molecular docking.
- Other hosted NVIDIA BioNeMo models selected by the agent when appropriate.

### Prompt 1: Curate the compound library

```text
Download a publicly available FDA-approved compound library and curate a set of 32 compounds for small-scale screening. Prepare the library for molecular docking with NVIDIA BioNeMo.

Record the data source, explain how the compounds were selected, and visualize the structures of the compounds.
```

### Prompt 2: Screen the library by docking to BACE1

```text
Use the official NVIDIA BioNeMo Agent Toolkit and hosted NVIDIA inference endpoints on build.nvidia.com.

Dock the curated compound library to BACE1. Select the top 2 hits for verification and visualize the target-ligand binding structure.

Identify an appropriate public BACE1 structure, prepare the target and compounds, select suitable workflow defaults, run the small-scale screen, and summarize the ranked results.
```

## 2. Generate caffeine analogues

### Use case

Analogue generation explores chemical space around a known starting molecule. Caffeine is a familiar bioactive xanthine that interacts with adenosine receptors, a receptor family involved in neural signaling and other physiological processes. Creating caffeine analogues allows researchers to explore structure-activity relationships and search for molecules with improved receptor potency, receptor-subtype selectivity, physicochemical properties, or metabolic behavior.

### NVIDIA resources

- **GenMol NIM** for molecular generation.
- **NVIDIA BioNeMo Agent Toolkit** for preparing the request and organizing the generated molecules.

### Prompt

```text
Use the official NVIDIA BioNeMo Agent Toolkit and the hosted GenMol endpoint on build.nvidia.com.

Generate a small, chemically diverse set of analogues for caffeine. Visualize the structures.

Select suitable workflow defaults and summarize the proposed molecules and their main chemical variations.
```

## 3. Design protein binders against BACE1

### Use case

De novo protein binder design proposes new protein sequences intended to recognize a selected target. In this activity, the agent assembles a multistage NVIDIA BioNeMo workflow to design and rank binders against BACE1.

### NVIDIA resources

- **RFdiffusion NIM** for designing candidate binder backbones.
- **ProteinMPNN NIM** for designing candidate sequences.
- **NVIDIA structure-prediction NIMs** selected by the agent for evaluating candidate complexes.
- **NVIDIA BioNeMo Agent Toolkit** for orchestrating the full workflow.

### Prompt

```text
Use the official NVIDIA BioNeMo Agent Toolkit and hosted NVIDIA inference endpoints on build.nvidia.com.

Design protein binders against BACE1 using the protein-binder-design blueprint.
Generate two backbones and 5 sequences per backbone.
Verify the top hits for each backbone and visualize the top protein complex structures.

Identify an appropriate public BACE1 structure, select a suitable target region and workflow defaults, run the binder-design workflow, rank the candidates, and summarize the results.
```

## 4. Run a germline pipeline on human whole-genome sequencing data

### Use case

Germline variant calling identifies inherited genomic variants from whole-genome sequencing data. In this activity, the agent obtains a public human WGS sample and uses GPU-accelerated NVIDIA Parabricks to process the sample and call variants.

### NVIDIA resources

- **NVIDIA Parabricks** for GPU-accelerated germline analysis.
- A local or cloud NVIDIA GPU environment capable of running Parabricks.

### Prompt 1: Download a human WGS sample

```text
Download a publicly available human whole-genome sequencing file and prepare for analysis with NVIDIA Parabricks.

Confirm the data source and sample information.
```

### Prompt 2: Run the germline pipeline

```text
Use NVIDIA Parabricks to run the germline pipeline on the human WGS sample.

Check the available GPU environment and Parabricks version, identify compatible public reference resources, select suitable workflow defaults, run the pipeline, and summarize the results.
```

## Troubleshooting

- **`401` or `403` response:** Ask the coding agent to verify that the attached key came from NVIDIA Build and is configured for the current session.
- **The agent cannot find a BioNeMo skill:** Ask it to reinstall the toolkit from the official repository and determine whether a restart is required.
- **The run takes too long:** Ask the agent to reduce the workload while preserving the scientific objective.
- **Some candidates fail during processing:** Ask the agent to report the failures and continue with candidates that pass its validation steps.

## Official resources

- [NVIDIA Build: Biology](https://build.nvidia.com/explore/biology)
- [NVIDIA BioNeMo Agent Toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit)
- [NVIDIA BioNeMo GitHub organization](https://github.com/NVIDIA-BioNeMo)
- [NVIDIA healthcare and life-sciences solutions](https://www.nvidia.com/en-us/industries/healthcare-life-sciences/)
- [NVIDIA Parabricks documentation](https://docs.nvidia.com/clara/parabricks/latest/)
- [DrugCentral downloads](https://drugcentral.org/download)
- [RCSB Protein Data Bank](https://www.rcsb.org/)
