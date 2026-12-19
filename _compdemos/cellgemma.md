---
title: CellGemma on the Fred Hutch Cluster
main_author: Robert McDermott
primary_reviewers:
---

Run Google DeepMind's **CellGemma** (`google/cellgemma-e4b`) as Slurm batch jobs on the Fred Hutch HPC cluster using the scripts, notebooks, and toolkit in [FredHutch/cellgemma-fh-slurm](https://github.com/FredHutch/cellgemma-fh-slurm). Everything runs under your own user account with no root access, no administrator-installed modules, and no background services.

**Research use only.** CellGemma predictions are hypotheses that require laboratory validation. Do not use them for clinical diagnosis, patient care, or medical decisions. Follow Fred Hutch's [Guidelines for AI Use on Fred Hutch HPC](/scicomputing/ai_on_fh_hpc/) when working with sensitive or patient-derived data.
{: .notice--warning}

## Overview

CellGemma (`google/cellgemma-e4b`) predicts how a human cell's gene expression changes after a perturbation: a small-molecule drug, a CRISPR knockdown or activation, a cytokine, or a clinical treatment. Built on the Gemma 4 language model, it is **not a chatbot**. You supply a control cell and a perturbation, and it returns a ranked list of genes that go up or down. A small dataset-specific decoder turns that list into predicted log-fold changes for roughly 20,000 genes.

A typical workflow is a **virtual screen**: evaluating thousands of drugs or gene knockdowns on a single cell type and ranking them by their predicted effect on readout genes of interest. Virtual screens run on the cluster as Slurm array jobs across NVIDIA L40S GPUs in the `chorus` partition.

### How the Workflow Fits Together

```mermaid
flowchart LR
    A["Cluster login node<br/>slurm/setup.sh: environment + model (once)<br/>slurm/submit_screen.sh: check, shard, submit"] --> B["chorus partition (L40S GPU nodes)<br/>array job: one NVIDIA L40S per task<br/>vLLM runs CellGemma in the job"]
    B --> C["campus-new partition (CPU)<br/>merge job: combine shards,<br/>rank perturbations"]
    C --> D["Your lab storage folder<br/>merged/summary.csv<br/>vectors, provenance, logs"]
```

- **One-time setup** installs a standalone Python environment and downloads the model (~16 GB) into your lab's shared storage. One lab member can do this for the entire lab.
- **Batch array jobs** each load the model onto one L40S GPU, process their assigned shard of perturbations, checkpoint progress, and exit.
- **A merge job** runs automatically on a CPU node after all array tasks complete and writes the combined ranked summary table (`merged/summary.csv`).

### Repository Layout

The [FredHutch/cellgemma-fh-slurm](https://github.com/FredHutch/cellgemma-fh-slurm) repository contains:

| Folder | Contents |
|---|---|
| `slurm/` | Setup, shared settings (`env.sh`), screen submission and resume (`submit_screen.sh`), array and merge jobs, single-prediction, preprocessing, JupyterLab, API-server, and Apptainer scripts |
| `scripts/` | GPU checks and verification (`linux_gpu.py`), model download, knockdown screen CSV builder, results summary (`analyze_screen.py`), smoke test, and benchmark |
| `examples/screens/` | Ready-to-run drug, K562 knockdown, and dose-response example screens |
| `notebooks/` | Quick start, virtual drug screen, and custom control cell notebooks |
| `src/cellgemma_kit/` | Python toolkit and `cellgemma` CLI |
| `vllm/` | CellGemma chat template and vLLM server launch script |
| `requirements/` | Pinned package versions for the cluster's GPU nodes |
| `tests/` | Unit and pipeline tests that run locally without a GPU or Slurm |

## Quick Start

If you are already familiar with the Fred Hutch Slurm cluster, these commands run setup, verify an L40S node, and submit the 14-drug example screen. Replace `lastname_f` with your lab's Fast storage directory name.

```bash
# 1. From a cluster login node: clone the repository and point it at your lab storage
git clone https://github.com/FredHutch/cellgemma-fh-slurm.git ~/cellgemma-fh-slurm
cd ~/cellgemma-fh-slurm
export CELLGEMMA_VENV=/fh/fast/lastname_f/cellgemma/envs/cellgemma
export CELLGEMMA_MODEL_DIR=/fh/fast/lastname_f/cellgemma/models/cellgemma-e4b

# 2. Install the Python environment and download the model (once, ~30 minutes)
bash slurm/setup.sh

# 3. Verify the GPU stack once on an L40S node
srun --partition=chorus --gpus=l40s:1 --cpus-per-task=8 --time=01:00:00 --pty bash
source slurm/env.sh && cellgemma_activate && python scripts/linux_gpu.py verify
exit

# 4. Submit a screen (you can log off while it queues and runs)
module purge
source slurm/env.sh && cellgemma_activate
slurm/submit_screen.sh --csv examples/screens/drug_screen_example.csv \
  --out /fh/fast/lastname_f/cellgemma/runs/$USER/drugs --shards 2 --replicates 10 \
  --max-new-tokens 8192 --readout "CD274 B2M"

# 5. Later, once squeue no longer lists the jobs and screen-status reports "Merged results"
squeue -u $USER
cellgemma screen-status /fh/fast/lastname_f/cellgemma/runs/$USER/drugs
python scripts/analyze_screen.py /fh/fast/lastname_f/cellgemma/runs/$USER/drugs
```

## Before You Start

### Prerequisites

- **A Fred Hutch HPC account** with access to Slurm (`sbatch`, `srun`, `squeue`, `scancel`) and the `chorus` GPU partition. See [Computing Resource Access Methods](/scicomputing/access_methods/) and [Credentials](/scicomputing/access_credentials/) for connecting on campus or over VPN. If a `chorus` submission is rejected, contact Scientific Computing (`scicomp`) to request access.
- **Write access to your home directory and a lab storage directory** readable from compute nodes, such as your lab's [Fast storage](/scicomputing/store_posix/) (`/fh/fast/lastname_f/`, where `lastname_f` is your PI's last name and first initial).
- **About 31 GB free in lab storage** for a shared installation: ~15 GB for the Python environment and ~16 GB for the model weights. Individual screen runs need additional space (see [Sizing Shards, Time Limits, and Storage](#sizing-shards-time-limits-and-storage)).
- **One-time internet access during setup** (from a login node or a CPU batch job) to reach GitHub, PyPI, Hugging Face, and the `uv` installer. All inference jobs run offline (`HF_HUB_OFFLINE=1`).

You do **not** need `sudo`, root privileges, Docker, or administrator-installed environment modules.

### Cluster Requirements and Partitions

For current cluster policies and limits, see [Computing with GPUs](/scicomputing/compute_gpu/), [Cluster Partitions](/compdemos/gizmo_partition_index/), and [Computing Job Management](/scicomputing/compute_jobs/).

| Cluster Requirement | Impact on CellGemma |
|---|---|
| **Only the `chorus` partition can run CellGemma.** Its GPU nodes provide NVIDIA L40S GPUs (compute capability 8.9, ~44 GB usable VRAM) and AMD EPYC x86_64 CPUs | Every GPU job requests `--partition=chorus --gpus=l40s:1` |
| Older consumer-grade GPUs (GTX 1080 Ti / RTX 2080 Ti in `campus-new` or `short`) have ~11 GB VRAM and no native BF16 | CellGemma cannot run on them. A generic GPU request or default [`grabnode`](/compdemos/grabnode/) session may land there, so always request `--partition=chorus` |
| `chorus` jobs must request 1 to 4 GPUs and at most 8 CPUs (default wall time 1 day, maximum 5 days) | Job scripts request 1 L40S GPU and 8 CPUs. Split large screens so each shard finishes well within 1 day |
| `chorus` GPU capacity is shared across Fred Hutch | Very wide arrays mostly wait in the queue; use moderate shard counts |
| CPU-only work runs on `campus-new` | Merging screen shards and preprocessing `.h5ad` files run on `campus-new` |
| RAM is not scheduled directly; `--mem` is advisory | Request roughly 1 CPU per 4 GB of RAM needed (see [Job Management](/scicomputing/compute_jobs/#memory)) |
| GPU nodes run a newer Linux OS than general-purpose login nodes | The CellGemma scripts do not rely on environment modules. Run `module purge` before submitting from a general-purpose login node so incompatible modules do not leak into jobs, or submit from the GPU cluster login node whose OS matches `chorus` |
| Compute nodes provide fast node-local temporary storage | Jobs store vLLM and Hugging Face caches in [`$TMPDIR`](/compdemos/tmpdir/), which is cleaned up when the job ends |

### Where Files Go

| Component | Recommended Location | Approximate Size |
|---|---|---|
| Repository clone (scripts, examples, notebooks) | Home directory, e.g. `~/cellgemma-fh-slurm` | A few MB |
| `uv` package manager | `~/.local/bin` | ~40 MB |
| Python virtual environment (`CELLGEMMA_VENV`) | Lab storage (`/fh/fast/lastname_f/...`) | ~15 GB |
| Standalone Python 3.12 installed by `uv` | Lab storage, alongside `CELLGEMMA_VENV` | ~100 MB |
| Package download cache (safe to remove after setup) | Lab storage, alongside `CELLGEMMA_VENV` | ~10 GB |
| Model weights (`CELLGEMMA_MODEL_DIR`) | Lab storage (`/fh/fast/lastname_f/...`) | ~16 GB |
| Screen run directories (inputs, shards, results, logs) | Lab storage, e.g. `/fh/fast/lastname_f/cellgemma/runs/$USER/` | Depends on screen size |
| Runtime vLLM and Hugging Face caches | Node-local `$TMPDIR` | Removed when job finishes |
| Connection info files (JupyterLab / API server) | Home directory (`chmod` user-only) | Tiny |

Keep the environment, model weights, and run directories out of your home directory: home quotas are small, and all compute nodes need access to shared lab storage.

### What Requires Administrator Support

Three cluster-level dependencies are outside user control:

- **NVIDIA driver R580 or newer on `chorus` nodes.** The pinned PyTorch and vLLM packages use CUDA 13 wheels that require driver R580+. `python scripts/linux_gpu.py check` verifies the driver version. If a node has an older driver, contact `scicomp`.
- **SSH access from a login node to a compute node running your job.** This is needed only for the optional JupyterLab or API-server SSH tunnels in [Interactive Work on a GPU Node](#interactive-work-on-a-gpu-node); batch jobs do not require it.
- **Apptainer**, needed only if you choose the optional container route under [Alternative: Apptainer Container](#alternative-apptainer-container).

### Data Governance and Privacy

Public datasets and standard cell-line data are low risk. Patient-derived expression profiles may be sensitive or regulated research data: follow your data-use agreements, keep inputs and outputs on approved Fred Hutch storage, and consult [Guidelines for AI Use on Fred Hutch HPC](/scicomputing/ai_on_fh_hpc/).

All model inference runs locally on the cluster with `HF_HUB_OFFLINE=1` and `VLLM_NO_USAGE_STATS=1`. The only optional external lookups in the repository are `cellgemma smiles` (which sends compound names to PubChem) and an opt-in Enrichr cell in one notebook (disabled by default).

## CellGemma Concepts

Understanding how CellGemma represents cells, perturbations, decoders, and sampling helps you design meaningful screens and interpret outputs correctly.

### How a Prediction Works

CellGemma (`google/cellgemma-e4b`) is an open-weights model released by Google DeepMind under the Apache 2.0 license. Rather than free-form chat, it consumes a strictly formatted prompt describing a **control cell** and a **perturbation**, and outputs a ranked list of up-regulated (`+GENE`) and down-regulated (`-GENE`) genes. A lightweight dataset-specific **decoder** then converts that ranked list into predicted expression values and log-fold changes across roughly 20,000 genes. You never construct prompts manually; the toolkit formats them to match training exactly.

```mermaid
flowchart LR
    A["Prompt<br/>fixed preamble<br/>+ perturbation<br/>+ control cell top 1,000 genes<br/>+ control cell after dataset mean shift"] --> B["CellGemma on one L40S GPU<br/>generates +GENE -GENE ... in ranked order"]
    B --> C["Decoder (CPU, milliseconds)<br/>predicted expression and<br/>log-fold change for ~20,000 genes"]
```

- **Cells as sentences.** A cell's expression profile is encoded as its genes ranked from highest to lowest expression ("cell sentence"). Each of 19,881 human protein-coding gene symbols (such as `CD274` or `MYC`) is a single token.
- **Mean shift and residual.** Every training dataset has a *mean shift* — the average change shared across all perturbations in that dataset. The prompt includes the control cell after this shift, and CellGemma predicts the **residual** (the perturbation-specific effect beyond the shared shift). Total predicted log-fold change includes that shared shift, so **always compare perturbations on their residuals**, not only on total log-fold change.
- **Output length truncation.** The model emits roughly 2 tokens per gene (`+` or `-` plus the gene token). `--max-new-tokens 1024` yields roughly the top 512 genes, whereas `8192` is Google's full-length evaluation setting (median ~1,800 genes written on L40S, mostly ending naturally before the cap, at roughly 7.6x the GPU time of 1,024). Any gene omitted from a sample receives only the decoder's shared baseline for that sample (see [Choosing the Output Length](#choosing-the-output-length)).

### Perturbation Types

| Type | What You Supply | Example | Compatible Decoders |
|---|---|---|---|
| `drug` | Name, SMILES, concentration, and unit | Panobinostat, `Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1`, `0.5 uM` | `tahoe`, `sciplex`, `emeraldbay`, `l1000` |
| `knockdown` (CRISPRi) | Gene symbol(s) | `MYC`, or `MYC+MAX` for a dual knockdown | `k562`, `hepg2`, `jurkat`, `rpe1`, `vcc` |
| `activation` (CRISPRa) | Gene symbol(s) | `CEBPA` | `norman` |
| `cytokine` | Cytokine gene symbol | `IFNG` | `parse`, `dong` |
| `clinical` | Treatment name | `anti-PD-1` | `tisch` |
| `raw` | Pre-formatted perturbation text (advanced) | Custom string | Any |

- For genetic perturbations, the toolkit automatically appends each gene's **knowledge-graph sentence** (protein-interaction neighbors such as `MYC functional MAX`) from the model's `kg_sentences.json`. Genes without an entry cannot be used and are flagged during validation.
- Drug structures should be **RDKit canonical SMILES**. `cellgemma smiles Panobinostat` queries PubChem and canonicalizes the SMILES string (note: this sends the drug name to PubChem). For drug combinations, separate names, SMILES, and concentrations with `;`.

### Decoders

Each decoder encodes one training dataset's normalization and assay context. **Decoders are not interchangeable across assay types** (for example, running a knockdown with a drug decoder produces meaningless output; `cellgemma screen --check` rejects mismatches). Two decoders ship with 100 bundled control cells each so you can test immediately.

| Decoder | Assay and Context | Library Depth | Bundled Control Cells |
|---|---|---:|---|
| `tahoe` | Single-cell drug screen, ~50 cancer cell lines (Tahoe-100M) | 1,543 | 100 A549 lung cancer cells |
| `emeraldbay` | Single-cell cancer pharmacology, targeted drugs and combinations | 1,988 | None |
| `sciplex` | A549, K562, and MCF7 across concentrations (SciPlex 3) | 1,063 | None |
| `l1000` | **Bulk** LINCS L1000 drug screen (do not mix with single-cell data) | n/a | None |
| `k562` | K562 CRISPRi Perturb-seq | 12,142 | 100 K562 leukemia cells |
| `hepg2`, `jurkat`, `rpe1` | CRISPRi Perturb-seq in those respective cell lines | 12,142 | None |
| `norman` | K562 single and pairwise CRISPRa | 12,441 | None |
| `vcc` | Embryonic stem cell knockdowns (Virtual Cell Challenge) | 52,343 | None |
| `parse` | PBMCs from multiple donors stimulated with cytokines | 52,998 | None |
| `dong` | PBMC single and combined cytokines | 2,856 | None |
| `tisch` | Patient tumor microenvironments under clinical therapies (pre-normalized) | n/a | None |

Run `cellgemma info` to print this table. The default decoder is `tahoe`, so **always pass `--decoder` for non-drug perturbations**.

### Control Cells, Replicates, and Seeds

- **Control cells.** Start from either a bundled control cell (`--cell-index 0` through `99` for `tahoe` or `k562`) or a profile generated from your own single-cell raw counts using `cellgemma preprocess` (see [Using Your Own Control Cells](#using-your-own-control-cells)). Never hand-normalize control profiles.
- **Replicates and sampling.** CellGemma uses stochastic sampling (`temperature=0.7`, `top_p=0.95`, `top_k=64`, matching Google's evaluation settings), so individual samples differ. Each **replicate** is an independent sample from the same prompt. Run multiple replicates (batch screens default to 10) and prioritize genes called consistently across replicates. Replicate spread reflects the model's sampling variance — **not** biological variability or prediction accuracy.
- **Seeds.** Supplying `--seed` makes runs repeatable on identical hardware and software. Screen runs record both the base seed and per-task seeds in `provenance.json`.

### Performance, Good Uses, and Limits

In Google's technical report, across 32 held-out test settings CellGemma recovered 49% of achievable signal on differential-expression correlation versus 33% for a mean-shift baseline. Independent benchmarks are not yet available. Selected Pearson correlations (predicted vs. measured change; higher is better):

| Dataset and Split | CellGemma | Mean-Shift Baseline |
|---|---:|---:|
| Tahoe drugs, unseen perturbation | 0.56 | 0.26 |
| Tahoe drugs, unseen cell line | 0.73 | 0.59 |
| Norman CRISPRa, both genes seen | 0.74 | 0.53 |
| K562 knockdown, unseen perturbation | 0.45 | 0.34 |
| TISCH clinical, cross-study | 0.28 | 0.05 |
| Virtual Cell Challenge, unseen perturbation | 0.16 | 0.11 |

**Good uses:**

- **Drug prioritization:** rank a compound library by predicted effect on a target gene or pathway.
- **Antigen and checkpoint modulation:** nominate drugs or knockdowns predicted to elevate CAR T or antibody targets (such as `CD274`, `B2M`, or HLA genes).
- **Target nomination:** genome-wide knockdown screens in K562, HepG2, Jurkat, or RPE1.
- **Combination hypotheses:** dual knockdowns and drug pairs where experimental coverage is sparse.
- **Mechanism of action and cytokine biology:** compare predicted residual signatures across compounds or PBMC cytokine responses.

**Key limits:**

- Every prediction is a hypothesis requiring wet-lab confirmation.
- Accuracy drops as cell types or perturbations move further from the training datasets; review the [model card](https://huggingface.co/google/cellgemma-e4b) and [technical report](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf) before applying to new contexts.
- Short outputs (`1024` tokens) omit lower-ranked genes, leaving them at baseline only.
- Total predicted log-fold changes include the dataset mean shift; rank perturbations on residuals and screen z-scores.

### Glossary

| Term | Meaning |
|---|---|
| Perturbation | Intervention applied to the cell (drug, knockdown, activation, cytokine, or clinical therapy) |
| Control profile | Unperturbed starting state encoded as log1p-normalized expression |
| Decoder | Dataset-specific network converting ranked gene lists into numeric expression and log-fold changes |
| Pseudobulk | Raw counts summed across multiple cells to reduce single-cell sparsity |
| Mean shift | Average expression change shared across all perturbations in a dataset |
| Residual | Perturbation-specific change beyond the shared mean shift |
| LFC | Log-fold change (`predicted - control`, natural-log scale) |
| Replicate / sample | One independent stochastic generation from the same prompt |
| Token | Model input/output unit (~2 tokens per predicted gene) |
| Readout gene | Gene explicitly scored and ranked across a screen |
| Shard | Subset of a screen executed by one Slurm array task on one GPU |
| SMILES | Canonical text representation of a chemical structure |

## One-Time Setup

Setup installs a standalone Python 3.12 virtual environment (with vLLM, PyTorch, Transformers, and `cellgemma_kit`) and downloads the model weights. It runs under your own account from a cluster login node (or a CPU batch job) and needs no GPU. Plan for about 30 minutes, mostly downloading.

If someone in your lab has already installed CellGemma into shared lab storage, skip directly to [Join a Lab Installation](#join-a-lab-installation).
{: .notice--info}

### Clone the Repository and Configure Storage Paths

Log in to a cluster login node (ideally the GPU cluster login node so your interactive OS matches `chorus`) and clone the repository into your home directory:

```bash
git clone https://github.com/FredHutch/cellgemma-fh-slurm.git ~/cellgemma-fh-slurm
cd ~/cellgemma-fh-slurm
```

Keep your own clone in your home directory — it is small, and notebooks and verification reports write into it.

Next, pick a directory in your lab's shared Fast storage (`/fh/fast/lastname_f/cellgemma`) and export `CELLGEMMA_VENV` and `CELLGEMMA_MODEL_DIR` in `~/.bashrc` so every shell and Slurm job inherits them:

```bash
cat >> ~/.bashrc <<'EOF'
# CellGemma on the cluster (https://github.com/FredHutch/cellgemma-fh-slurm)
export CELLGEMMA_VENV=/fh/fast/lastname_f/cellgemma/envs/cellgemma
export CELLGEMMA_MODEL_DIR=/fh/fast/lastname_f/cellgemma/models/cellgemma-e4b
EOF
source ~/.bashrc
```

Alternatively, replace the two `CHANGE_ME` placeholders directly in `slurm/env.sh`. Setup stops with an error if either path still contains `CHANGE_ME`.

### Run Setup

```bash
bash slurm/setup.sh
```

`setup.sh` installs `uv` into `~/.local/bin` if not already present, prints a summary of target paths and free disk space, and prompts for confirmation:

```text
CellGemma setup will:
  Python 3.12 environment with Transformers and vLLM 0.34.0, CUDA 13 wheels (create the environment)
      -> /fh/fast/lastname_f/cellgemma/envs/cellgemma
  Download google/cellgemma-e4b@6212145e0131 from Hugging Face (15.6 GB)
      -> /fh/fast/lastname_f/cellgemma/models/cellgemma-e4b
Volume containing /fh/fast/lastname_f: 2400.0 GB free, 31 GB required.
Proceed? [y/N]
```

Enter `y`. Setup then:

1. Creates a standalone Python 3.12 virtual environment and installs the pinned packages in `requirements/linux-cuda13-py312.txt` (vLLM 0.34.0, PyTorch 2.14.0 with CUDA 13 wheels, Transformers 5.22.2, and dependencies). Both `uv`'s Python binary and download cache are placed next to `CELLGEMMA_VENV` in lab storage rather than in your home directory.
2. Downloads a pinned revision of `google/cellgemma-e4b` from Hugging Face (no Hugging Face account or token is required) and records the commit hash in `.cellgemma_revision`.
3. Sets read permissions on created files so other members of your lab can share the installation.

Setup is idempotent and resumable: re-running `bash slurm/setup.sh` completes only missing steps and resumes interrupted downloads. It also works from a general-purpose login node with an older OS because `uv` installs a standalone Python and the exact wheel builds required by `chorus` nodes.

#### Running Setup as a CPU Batch Job

If you prefer to disconnect while downloading, submit setup to `campus-new` with `--yes` (since batch jobs have no interactive terminal):

```bash
sbatch --partition=campus-new --cpus-per-task=4 --time=03:00:00 --output=setup-%j.out \
  --wrap "bash slurm/setup.sh --yes"
tail -f setup-*.out
```

### Activate the Environment in New Shells

```bash
cd ~/cellgemma-fh-slurm
source slurm/env.sh && cellgemma_activate
cellgemma info          # lists all 13 decoders to confirm the environment works
```

`cellgemma_activate` adds the environment's Python and the `cellgemma` CLI to your `PATH`. Batch scripts invoke this automatically.

### Join a Lab Installation

One person installs the environment and model; everyone else reuses them read-only:

1. Clone `https://github.com/FredHutch/cellgemma-fh-slurm.git` into your own home directory (`~/cellgemma-fh-slurm`).
2. Add the same two `export` lines (`CELLGEMMA_VENV` and `CELLGEMMA_MODEL_DIR`) to your `~/.bashrc`, pointing to the lab's shared paths.
3. Skip `slurm/setup.sh`. Activate the environment (`source slurm/env.sh && cellgemma_activate`) and run the verification in [Checking the GPU Node](#checking-the-gpu-node) once.

Your personal clone supplies the scripts and `cellgemma_kit` Python code while the shared environment provides the heavy third-party packages. Keep your run outputs in your own subfolder, such as `/fh/fast/lastname_f/cellgemma/runs/$USER/`. Running `slurm/setup.sh` against another user's installation will never modify their files.

### Updating and Removing

To update the repository scripts and toolkit:

```bash
cd ~/cellgemma-fh-slurm && git pull
```

If an update modifies `requirements/linux-cuda13-py312.txt`, the owner of the shared environment should re-run `bash slurm/setup.sh`. Existing run directories store their exact software and model versions in `provenance.json`.

To remove a complete installation (first confirm no lab members are using a shared copy):

```bash
rm -rf "$CELLGEMMA_VENV" "$(dirname "$CELLGEMMA_VENV")/python" "$(dirname "$CELLGEMMA_VENV")"/uv-cache-*
rm -rf "$CELLGEMMA_MODEL_DIR" ~/cellgemma-fh-slurm
# Optional: remove uv and delete the export lines from ~/.bashrc
rm -f ~/.local/bin/uv ~/.local/bin/uvx
```

### Alternative: Apptainer Container

If you prefer running vLLM inside the official container image via [Apptainer](/compdemos/Apptainer/) (load the Apptainer module first if `apptainer` is not on your `PATH`; on `chorus` nodes Apptainer is installed at the OS level):

```bash
bash slurm/build_apptainer.sh /fh/fast/lastname_f/cellgemma/vllm-0.34.0.sif
echo 'export CELLGEMMA_SIF=/fh/fast/lastname_f/cellgemma/vllm-0.34.0.sif' >> ~/.bashrc
```

When `CELLGEMMA_SIF` is set, the job scripts invoke `apptainer exec --nv --cleanenv --writable-tmpfs`, automatically binding the model, repository, caches, run directory, and any control profile directory while forwarding settings via `APPTAINERENV_*`. Pass additional comma-separated bind paths with `CELLGEMMA_EXTRA_BINDS`. You still need the model download from `slurm/setup.sh`, and you still need the Python virtual environment for `.h5ad` preprocessing because the vLLM container does not include `anndata`.

## Checking the GPU Node

Before submitting screens, verify your setup on an L40S node once per environment (and again after package updates or unexpected failures). Full verification takes about 10 minutes.

### Get an Interactive L40S Session

```bash
srun --partition=chorus --gpus=l40s:1 --cpus-per-task=8 --time=01:00:00 --pty bash
```

You can also use [`grabnode`](/compdemos/grabnode/) if you explicitly select the `chorus` partition and 1 GPU. Confirm you landed on an L40S by running `nvidia-smi`, which must report `NVIDIA L40S`.

If your interactive login node has L40S GPUs and the same OS as `chorus`, you can run the lightweight `check` step (below) there without waiting for a Slurm allocation, but always run the full `verify` step inside a `chorus` allocation so you do not tie up shared login-node GPUs and so you validate the actual batch compute nodes.
{: .notice--info}

### Run Requirements Check

```bash
cd ~/cellgemma-fh-slurm
source slurm/env.sh && cellgemma_activate
python scripts/linux_gpu.py check
```

Expected output on a `chorus` L40S node (your paths and free space will differ):

```text
Checking this machine:
  OK  Linux x86_64, glibc 2.39
  OK  NVIDIA driver 595.91.07
  OK  GPU 0: NVIDIA L40S, 45 GiB, compute capability 8.9, 0.0 GiB in use
  OK  Disk for the environment: 3507215 GB free at /fh/fast/lastname_f/cellgemma/envs/cellgemma (ready)
  OK  Disk for the model: 3507215 GB free at /fh/fast/lastname_f/cellgemma/models/cellgemma-e4b (ready)
  OK  C compiler for vLLM's GPU kernels: /usr/bin/gcc
  OK  uv: /home/you/.local/bin/uv
```

Every line except `uv` (needed only during setup) must report `OK`. Common `NO` diagnostics:

| Message | Meaning and Action |
|---|---|
| `NO  NVIDIA driver ... (R580 or newer is required ...)` | The node's NVIDIA driver is too old for the CUDA 13 packages; contact `scicomp` |
| `NO  GPU 0: NVIDIA GeForce ... (needs compute capability 8.0+ ...)` | Session is not on a `chorus` node; exit and request `--partition=chorus --gpus=l40s:1` |
| `NO  nvidia-smi reported no usable GPU` | No GPU was allocated to the session |
| `NO  C compiler for vLLM's GPU kernels: none found` | vLLM (via Triton) needs `gcc` or `clang` at startup; see [Troubleshooting](#gpu-check-and-job-issues) |

### Run Full Verification

```bash
python scripts/linux_gpu.py verify
```

This runs four progressive checks using Google's reference example (Panobinostat 0.5 uM on a bundled A549 cell):

| Check | What It Proves | Typical Duration |
|---|---|---|
| `torch` | PyTorch detects the L40S GPU and supports BF16 | Seconds |
| `transformers` | Reference Transformers backend generates one 256-token sample | 2–3 minutes |
| `vllm` | In-process vLLM engine (used by all batch jobs) generates two samples | ~3 minutes |
| `server` | OpenAI-compatible vLLM server starts on loopback, passes the 4,128-token prompt smoke test, and shuts down cleanly | ~2 minutes |

Example passing summary:

```text
PASS  torch (0 s): {'torch': '2.14.0+cu130', 'cuda': '13.0', 'available': True, 'device': 'NVIDIA L40S', 'bf16': True}
PASS  transformers (145.5 s): 1 sample(s), genes called [128], finish ['length'], known HDAC-inhibitor genes in the top 40 each way: ['CA12', 'DHRS2', 'H1-0', 'H3-3B', 'HSP90AA1', 'MDM2', 'NDRG1', 'SMAD3']
PASS  vllm (172.4 s): 2 sample(s), genes called [128, 128], finish ['length', 'length'], known HDAC-inhibitor genes in the top 40 each way: ['CA12', 'DHRS2', 'H1-0', 'H3-3B', 'HSP90AA1', 'MDM2', 'NDRG1', 'SMAD3']
PASS  server (101.3 s): see /home/you/cellgemma-fh-slurm/results/verify-<gpu-node>-20261207-231850/smoke_test.log
All checks passed. Report and logs: /home/you/cellgemma-fh-slurm/results/verify-<gpu-node>-20261207-231850
```

Keep the generated report folder (`report.json`, `nvidia-smi.txt`, `packages.txt`, and logs) with your provenance records. You can skip slower checks on re-runs using `--skip server` or `--skip transformers server`. When finished, release the GPU immediately:

```bash
exit
```

## Running Your First Batch Job

Before launching a multi-GPU screen, submit a single unattended prediction to verify the end-to-end Slurm submission cycle.

### Submit and Monitor a Single Prediction

From your repository clone on a login node:

```bash
cd ~/cellgemma-fh-slurm
module purge
source slurm/env.sh && cellgemma_activate
sbatch slurm/predict_one.sbatch
```

This requests 1 L40S GPU in `chorus` for up to 1 hour, runs Panobinostat (0.5 uM) on a bundled A549 cell with 3 replicates of 1,024 tokens, writes `results/panobinostat-JOBID.json`, and exits. Monitor progress with:

```bash
squeue -u $USER                       # PD = pending, R = running; absent when finished
tail -f cellgemma-predict-JOBID.out   # job log in your submission directory
```

Model loading and kernel compilation take a few minutes; inference takes roughly a minute. The log ends with a consensus table of the top 25 genes:

```text
dir  gene          freq   rank   mean LFC       sd
up   H1-0          1.00    0.3     0.4120   0.0251
...
```

### Read the JSON Output

`results/panobinostat-JOBID.json` contains:

| Field | Meaning |
|---|---|
| `perturbation` | Perturbation type, label, and exact prompt text |
| `decoder`, `control_id` | Decoder name and control cell identifier |
| `sampling` | Temperature, top-p, top-k, token limit, and base seed |
| `replicates` | Per-sample ranked `up`/`down` gene lists, `finish_reason` (`stop` or `length`), and token count |
| `replicate_overlap_top50` | Mean Jaccard overlap among samples' top 50 genes |
| `top_genes` | Consensus table (`frequency`, `mean_rank`, `mean_lfc`, `sd_lfc`, `mean_residual`) |
| `genes`, `mean_lfc`, `sd_lfc`, `mean_residual` | Full decoded vectors across ~20,000 genes |
| `provenance` | Model revision, toolkit version, backend/package versions, prompt digest, and timestamp |

Inspect the output in Python:

```python
import json
import pandas as pd

with open("results/panobinostat-JOBID.json") as fh:
    r = json.load(fh)
print(pd.DataFrame(r["top_genes"]).head(15))
lfc = dict(zip(r["genes"], r["mean_lfc"]))
print("MDM2 predicted log-fold change:", lfc["MDM2"])
```

Prioritize genes with `frequency` near `1.0` and compare across perturbations using `mean_residual`.

### Customize for Other Perturbations

Copy `slurm/predict_one.sbatch` and modify the `cellgemma predict` flags:

```bash
# A drug at another concentration (look up canonical SMILES via: cellgemma smiles Vorinostat)
--decoder tahoe --drug Vorinostat --smiles 'O=C(CCCCCCC(=O)Nc1ccccc1)NO' --concentration 1 --unit uM

# A single or dual CRISPRi knockdown on a bundled K562 cell
--decoder k562 --cell-index 0 --knockdown MYC
--decoder k562 --cell-index 0 --knockdown MYC MAX

# Your own control profile (decoder is read from the profile JSON)
--control-json /fh/fast/lastname_f/cellgemma/controls/a549_dmso.json --drug ...

# CRISPRa activation, cytokine, or clinical therapy (require a matching control profile)
--control-json k562_norman.json --activation CEBPA
--control-json pbmc_parse.json --cytokine IFNG
--control-json tumor_tisch.json --clinical anti-PD-1
```

To inspect the exact prompt sent to CellGemma without using a GPU:

```bash
cellgemma prompt --decoder k562 --knockdown MYC
```

For more than a handful of perturbations, use a [batch screen](#running-batch-screens) so the model loads once per GPU and processes perturbations in batches.

## Running Batch Screens

A **screen** is a CSV of perturbations evaluated against a single control cell. `slurm/submit_screen.sh` handles the entire pipeline from a login node in one command:

1. **Validates** the CSV, decoder compatibility, control cell, and readout genes immediately on CPU so mistakes fail in seconds.
2. **Prepares** a run directory containing a copy of the CSV, sharded CSVs, and `run.env`.
3. **Submits a Slurm array job** on `chorus` (one L40S GPU per shard, running vLLM in-process).
4. **Submits a dependent merge job** on `campus-new` that combines all shards into `merged/summary.csv` only if every shard completed cleanly.

Start each login shell session with:

```bash
cd ~/cellgemma-fh-slurm
module purge
source slurm/env.sh && cellgemma_activate
RUNS=/fh/fast/lastname_f/cellgemma/runs/$USER
```

### Write and Validate the Screen CSV

Include one row per perturbation. Column order does not matter, and extra metadata columns (such as notes or mechanism of action) are ignored.

| Column | Used For |
|---|---|
| `id` | Unique row identifier (optional, but required if the same drug appears at multiple concentrations) |
| `type` | `drug`, `knockdown`, `activation`, `cytokine`, `clinical`, or `raw` |
| `name`, `smiles`, `concentration`, `unit` | Drug rows (`unit` defaults to `uM`; separate combination values with `;`) |
| `genes` | Gene symbols for genetic perturbations and cytokines (combine with `+`, e.g., `MYC+MAX`) |
| `text` | Pre-formatted perturbation text (`raw` type only) |

Example drug CSV (`examples/screens/drug_screen_example.csv`):

```csv
id,type,name,smiles,concentration,unit
panobinostat_0.5uM,drug,Panobinostat,Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1,0.5,uM
vorinostat_0.5uM,drug,Vorinostat,O=C(CCCCCCC(=O)Nc1ccccc1)NO,0.5,uM
pano_vorino,drug,Panobinostat;Vorinostat,Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1;O=C(CCCCCCC(=O)Nc1ccccc1)NO,0.1;0.5,uM
```

Example knockdown CSV (`examples/screens/k562_knockdown_example.csv`):

```csv
id,type,genes
kd_MYC,knockdown,MYC
kd_MAX,knockdown,MAX
kd_MYC_MAX,knockdown,MYC+MAX
```

Helper commands for building and validating CSVs:

- `cellgemma smiles Panobinostat Vorinostat` looks up drugs in PubChem and prints RDKit canonical SMILES (sends compound names to PubChem).
- `python scripts/make_knockdown_screen.py --decoder k562 --out genome_wide_k562.csv` generates a knockdown CSV of all genes with both a knowledge-graph sentence and a decoder entry (18,238 genes for `k562`). Use `--limit 20` for a pilot or `--genes-file my_genes.txt` for a custom list.
- Validate any CSV before submitting:

```bash
cellgemma screen --check --perturbations my_screen.csv --decoder k562 --readout GYPB HBG2 --replicates 10
```

Validation flags unknown genes, missing knowledge-graph sentences, missing SMILES, duplicate `id`s, unknown readout genes, or decoder/type mismatches along with exact line numbers.

### Run a Pilot and Submit the Screen

Before launching thousands of perturbations, time a 20-perturbation pilot and check `seconds_per_perturbation` in `merged/summary.csv`:

```bash
python scripts/make_knockdown_screen.py --decoder k562 --limit 20 --out pilot_k562.csv
slurm/submit_screen.sh --csv pilot_k562.csv --out $RUNS/pilot --shards 1 \
  --decoder k562 --replicates 10 --readout GYPB
```

Submit a full screen:

```bash
slurm/submit_screen.sh --csv examples/screens/drug_screen_example.csv --out $RUNS/drugs \
  --shards 2 --decoder tahoe --replicates 10 --max-new-tokens 8192 --readout "CD274 B2M"
```

#### `submit_screen.sh` Options

| Option | Default | Meaning |
|---|---|---|
| `--csv FILE` | Required | Screen CSV file |
| `--out RUN_DIR` | Required | New, empty output folder in lab storage |
| `--shards N` | `4` | Number of Slurm array tasks (1 L40S GPU each; at most the number of rows) |
| `--decoder NAME` | From `--control-json`, else `tahoe` | Decoder name (must match perturbation type) |
| `--cell-index I` | `0` | Bundled control cell index (`0`–`99` for `tahoe` and `k562`) |
| `--control-json FILE` | None | Path to your own control profile JSON |
| `--replicates R` | `10` | Independent samples per perturbation |
| `--max-new-tokens T` | `1024` | Output token cap (`8192` is full length; see below) |
| `--readout "G1 G2"` | None | Space-separated readout genes to score and rank (cannot be added after running) |
| `--seed S` | `1000` | Base seed (array task *i* uses `S + i`) |
| `--no-vectors` | Off | Skip ~20,000-gene full vectors (saves ~0.1–0.2 MB per perturbation) |
| `--chunk-size N` | `256` | Perturbations per checkpoint |
| `--time HH:MM:SS` | `24:00:00` | Wall-time limit per task (`chorus` maximum is 5 days) |
| `--backend NAME` | `vllm` | `vllm` (default), `transformers` (slow reference), or `mock` (synthetic test without model) |
| `--allow-decoder-mismatch` | Off | Allow perturbation types differing from decoder's assay (rarely appropriate) |
| `--dry-run` | Off | Validate and prepare run folder, print `sbatch` commands, submit nothing |

Pass extra `sbatch` flags (such as email notifications) via `SBATCH_ARGS`:

```bash
SBATCH_ARGS="--mail-type=END,FAIL --mail-user=<your-email>" slurm/submit_screen.sh ...
```

#### Run Folder Layout

```text
runs/$USER/drugs/
  input.csv              copy of the submitted CSV
  run.env                settings shared across every task, resume, and merge
  shards/shard_NNN.csv   one shard CSV per array task
  out_NNN/               checkpointed per-task outputs (resumable)
  logs/                  screen-ARRAYID_TASK.out and merge-JOBID.out
  jobs.log               submitted Slurm job IDs
  merged/                summary.csv, rows.jsonl, replicates.jsonl, vectors/, provenance.json
```

### Monitor Progress and Resume Failed Tasks

```bash
squeue -u $USER                           # queued (PD) and running (R) jobs
cellgemma screen-status $RUNS/drugs       # per-task completion progress
tail -f $RUNS/drugs/logs/screen-*_0.out   # follow one shard's log
```

Example `screen-status` output while running:

```text
task      done      of  state
0            7       7  done
1            3       7  partial

10 of 14 perturbations done in 2 task(s).

Jobs of this run in the queue:
  41234567_1      RUNNING     <gpu-node>
  41234568        PENDING     (Dependency)
Tasks are still queued or running. Check again later; the merge job writes merged/summary.csv when they finish.
```

To inspect why a job is still pending, run `squeue -j JOBID -o "%.18i %.9T %.30r"`. Results are ready once `screen-status` reports `Merged results`.

Because each task checkpoints every `--chunk-size` perturbations, if any task times out or fails, the merge job refuses to merge incomplete results and lists unfinished tasks. Inspect the failed task's log under `logs/`, fix any underlying error, and resume:

```bash
slurm/submit_screen.sh --resume $RUNS/drugs
```

`--resume` resubmits only incomplete tasks (skipping already completed perturbations) plus a fresh merge job, and also submits runs prepared with `--dry-run`. It refuses to run while any job from that run is still active in Slurm. To cancel an active run, cancel the IDs recorded in `jobs.log`:

```bash
scancel 41234567 41234568
```

### Choosing the Output Length

`--max-new-tokens` controls how many ranked genes the model writes per sample, which directly determines whether moderate-effect readout genes are scored or left at baseline only. Measured results from the 14-drug example screen on `chorus` L40S GPUs (10 replicates per drug, readouts `CD274` and `B2M`):

| Metric | 1,024 Tokens | 8,192 Tokens (Full Length) |
|---|---:|---:|
| Median genes written per sample | 512 | 1,806 |
| Samples truncated at token limit | 89% | 36% |
| Drugs calling `CD274` | 0 of 14 | 5 of 14 |
| Drugs calling `B2M` | 4 of 14 | 10 of 14 |
| GPU time per drug (10 replicates) | 3.8 s | 29 s |

Guidelines:

- **Use `8192` (full length)** when readout genes matter, for whole-transcriptome residual comparisons/clustering, and for final rankings (Google's evaluation setting). Most samples finish naturally around ~4,100 tokens, costing ~7.6x the GPU time of `1024`.
- **Use `1024`** for quick pipeline checks or inspecting each perturbation's strongest top ~500 responders (`top_up`, `top_down`).
- **For genome-wide screens, run two stages:** screen all perturbations at `8192` tokens with `1` replicate to shortlist candidates, then re-run the top few hundred at `8192` tokens with `10` replicates (see [Two-Stage Genome-Wide Knockdown Screen](#two-stage-genome-wide-knockdown-screen)).

### Sizing Shards, Time Limits, and Storage

Measured L40S throughput on `chorus` (two tasks of 7 drugs, 10 replicates each):

- **1,024 tokens:** ~0.38 s per sample (~2,550 output tokens/s per GPU)
- **8,192 tokens:** ~2.9 s per sample (~1,400 output tokens/s; ~4,100 tokens average)
- **Startup overhead:** ~4 minutes per task for model loading and kernel compilation

| Screen Size | Total Samples | Max Tokens | 1 GPU | 8 GPUs (8 Shards) |
|---|---:|---:|---:|---:|
| 14 drugs x 10 replicates (example) | 140 | 8,192 | ~7 min | — |
| 100 drugs x 3 replicates | 300 | 1,024 | ~2 min | — |
| 100 drugs x 10 replicates | 1,000 | 8,192 | ~50 min | ~6 min |
| 15,000 compounds x 1 replicate | 15,000 | 1,024 | ~1.6 h | ~12 min |
| 15,000 compounds x 10 replicates | 150,000 | 1,024 | ~16 h | ~2 h |
| 18,238 K562 knockdowns x 1 replicate | 18,238 | 8,192 | ~15 h | ~2 h |
| 18,238 K562 knockdowns x 10 replicates | 182,380 | 1,024 | ~20 h | ~2.5 h |
| 18,238 K562 knockdowns x 10 replicates | 182,380 | 8,192 | ~150 h | ~18 h |
| 300 shortlisted knockdowns x 10 replicates | 3,000 | 8,192 | ~2.4 h | ~18 min |

Larger shards batch more sequences concurrently and may run faster than the 7-drug benchmark; always confirm with a pilot. Choose shard counts so each task finishes well within 24 hours without requesting overly wide arrays on the shared `chorus` partition.

**Storage:** With full vectors enabled, allow ~0.2 MB per perturbation; `replicates.jsonl` takes ~8 KB per 1,024-token sample. Pass `--no-vectors` to store only readout scores and top genes.

### Manual Equivalent of `submit_screen.sh`

For advanced workflows or custom orchestration, `submit_screen.sh` automates these four steps:

```bash
cellgemma screen --check --perturbations screen.csv --decoder tahoe --readout CD274
cellgemma shard screen.csv --shards 4 --out runs/run1/shards
DECODER=tahoe REPLICATES=10 READOUT="CD274" sbatch --array=0-3 slurm/screen_task.sbatch runs/run1
# After all array tasks complete:
READOUT="CD274" sbatch slurm/merge_screen.sbatch runs/run1
```

## Reading and Interpreting Results

Once the merge job completes, `RUN_DIR/merged/` contains the full screen outputs:

| File | Contents |
|---|---|
| `summary.csv` | One row per perturbation, ranked by the first readout gene's z-score |
| `rows.jsonl` | Same summary records in JSON Lines format |
| `replicates.jsonl` | Raw per-sample output, parsed `up`/`down` gene lists, prompt SHA-256, and `finish_reason` |
| `vectors/chunk_*.npz` | Decoded ~20,000-gene vectors per perturbation (omitted if `--no-vectors`) |
| `provenance.json` | Model revision, toolkit and backend versions, decoder, control cell digest, sampling settings, and seeds |

### Quick Summary with `analyze_screen.py`

```bash
python scripts/analyze_screen.py $RUNS/drugs --top 10
python scripts/analyze_screen.py $RUNS/kd --readout GYPB --top 25 --csv top_gypb.csv
```

`analyze_screen.py` reports run quality (median genes called per sample and truncation rate), separates perturbations whose samples actually called each readout gene from baseline-only rows, and ranks called rows by `G_z` (automatically switching to `G_mean_residual` when more than 25% of rows are baseline-only).

### `summary.csv` Columns

Per-perturbation columns:

| Column | Meaning |
|---|---|
| `id`, `label`, `kind` | Perturbation identifiers and type |
| `backend` | `vllm-offline` for GPU batch jobs, or `mock` for synthetic test runs |
| `n_replicates` | Samples generated per perturbation |
| `mean_genes_called` | Average number of genes written per sample |
| `frac_truncated` | Fraction of samples hitting `--max-new-tokens` (high values indicate truncated gene lists) |
| `replicate_overlap_top50` | Mean Jaccard overlap of top 50 genes across replicates (`0` to `1`) |
| `top_up`, `top_down` | Consensus top up- and down-regulated genes, strongest first |
| `seconds_per_perturbation` | Measured GPU time per perturbation |

Per-readout gene `G` columns (for each gene passed to `--readout`):

| Column | Meaning |
|---|---|
| `G_mean_lfc` | Mean predicted log-fold change across replicates (includes shared dataset mean shift) |
| `G_mean_residual` | Mean perturbation-specific change beyond the shared mean shift |
| `G_frac_up`, `G_frac_down` | Fraction of samples calling `G` up or down |
| `G_baseline_only` | `True` when no sample wrote `G` (value comes solely from the shared baseline) |
| `G_sd_lfc` | Standard deviation across replicates |
| `G_t` | Consistency statistic: `mean_lfc / max(sd / sqrt(n_replicates), 0.001)` |
| `G_reference_z` | `G_t` standardized across all rows in the screen |
| `G_z` | Candidate score: equals `G_reference_z` if `G` was called in at least one sample, blank if `G_baseline_only` |

### Ranking Candidates

- **Distinguish calls vs. residuals.** `G_frac_up` / `G_frac_down` reflect changes relative to the control cell, whereas `G_mean_residual` reflects change relative to the dataset's shared mean shift. A gene can be called up relative to control yet have a negative residual if it rises less than the typical perturbation.
- **Rank by `G_z` when most rows called the gene.** Never sort by `G_reference_z` or `G_t` alone: baseline-only rows have zero variance across replicates, which inflates `G_t`.
- **Rank by call frequency and `G_mean_residual` when many rows are baseline-only** (common at 1,024 tokens). When baseline-only rows dominate the standardization, called rows can have shifted or negative z-scores even when called up.
- **Check effect magnitude.** Log-fold changes are on the natural-log scale (`0.06` is roughly a 6% change). Treat residuals within a few hundredths of zero as no clear signal, even if sample calls lean one direction.
- **Require multiple replicates for ranking.** With 1 replicate, SD, `t`, and z-scores are blank; z-scores are relative consistency scores within a screen, not statistical p-values. A strong candidate has high `G_frac_up` (or `G_frac_down`) and a matching-sign `G_mean_residual`.

### Whole-Genome Vectors, Per-Sample Output, and Provenance

Load full decoded matrices in Python:

```python
from cellgemma_kit.screen import load_vectors

ids, genes, residual = load_vectors(
    "/fh/fast/lastname_f/cellgemma/runs/<user>/drugs/merged",
    field="mean_residual",  # or "mean_lfc", "sd_lfc"
)
print(residual.shape)  # (perturbations, genes)
```

Compare perturbations on `mean_residual` rather than `mean_lfc`, because the shared mean shift otherwise makes unrelated perturbations appear correlated. See `notebooks/02_virtual_drug_screen.ipynb` for heatmap and similarity-matrix examples.

Each line in `replicates.jsonl` records one sample's raw text, parsed gene lists, `n_unknown_tokens` (normally `0`), `completion_tokens`, and `finish_reason` (`stop` or `length`).

**Record keeping:** Retain `run.env`, `jobs.log`, `merged/provenance.json`, your input CSV, your control profile (if custom), and your GPU verification report alongside any shared or published results. Because minor numerical shifts can occur across software or hardware versions, compare screens generated with the same environment.

## Using Your Own Control Cells

The bundled control cells cover only A549 (`tahoe`) and K562 (`k562`). To screen perturbations in your own cell type, build a **control profile** from your single-cell data and pass it via `--control-json`.

### Input Requirements

Provide an `.h5ad` (AnnData) file containing:

- **Raw integer counts** of **unperturbed control cells** (e.g., DMSO-treated or non-targeting guide cells). Pre-normalized or log-transformed matrices are rejected.
- **Uppercase human HGNC gene symbols** in `var_names` (or in a `var` column specified via `GENE_SYMBOL_COLUMN`).
- An `obs` column identifying the control cells (for example, `treatment == "DMSO"`).

`cellgemma preprocess` replicates CellGemma's training preprocessing: pseudobulking control counts, subsetting to the decoder's protein-coding genes, normalizing to the decoder's library depth, and applying `log1p`. Match the decoder to your assay (`tahoe` for cancer single-cell drug questions; `k562`/`hepg2`/`jurkat`/`rpe1` for CRISPRi knockdowns; `l1000` only for bulk L1000-like data).

### Build a Control Profile

Submit preprocessing as a CPU batch job on `campus-new`:

```bash
cd ~/cellgemma-fh-slurm
source slurm/env.sh && cellgemma_activate
H5AD=/fh/fast/lastname_f/data/a549_screen.h5ad DECODER=tahoe \
  CONTROL_KEY=treatment CONTROL_VALUE=DMSO LAYER=counts \
  OUT=/fh/fast/lastname_f/cellgemma/controls/a549_dmso.json \
  sbatch slurm/preprocess_control.sbatch
```

| Environment Variable | Meaning |
|---|---|
| `H5AD` | Input `.h5ad` file |
| `DECODER` | Target decoder name |
| `CONTROL_KEY`, `CONTROL_VALUE` | `obs` column and value selecting control cells |
| `LAYER` | AnnData layer holding raw counts (omit to use `X`) |
| `GENE_SYMBOL_COLUMN` | `var` column containing HGNC symbols (if `var_names` are Ensembl IDs) |
| `OUT` | Output control profile `.json` path |

For large `.h5ad` files, request additional CPUs as a memory proxy (~1 CPU per 4 GB RAM), e.g., `sbatch --cpus-per-task=8 ...` for ~32 GB. Small files can also be preprocessed directly in a shell:

```bash
cellgemma preprocess --h5ad a549_screen.h5ad --decoder tahoe --control-key treatment \
  --control-value DMSO --layer counts --out a549_dmso.json
```

Check the preprocessing log (`cellgemma-preprocess-JOBID.out`) for quality metrics:

```text
Wrote 1 control profile(s) to /fh/fast/lastname_f/cellgemma/controls/a549_dmso.json
Decoder gene coverage: 93.1% (18,402/19,763); counts kept in decoder genes: 88.4%
```

**Decoder gene coverage** should exceed ~70%. Lower coverage usually indicates Ensembl IDs or mouse gene symbols; set `GENE_SYMBOL_COLUMN` to an uppercase human HGNC symbol column.

### Use Profiles and Micro-Pseudobulks

Pass `--control-json` to `cellgemma predict` or `slurm/submit_screen.sh` (the decoder is inferred from the profile, and specifying a conflicting `--decoder` raises an error):

```bash
# Single prediction on a GPU node
cellgemma predict --backend vllm --control-json /fh/fast/lastname_f/cellgemma/controls/a549_dmso.json \
  --drug Panobinostat --smiles 'Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1' --concentration 0.5

# Batch screen
slurm/submit_screen.sh --csv examples/screens/drug_screen_example.csv --out $RUNS/drugs_own \
  --shards 2 --control-json /fh/fast/lastname_f/cellgemma/controls/a549_dmso.json \
  --replicates 10 --readout CD274
```

To assess sensitivity to the exact control cell state, generate multiple smaller pseudobulks with `--mode micro` (default `--k` matches training: 20 cells for `tahoe`, 3 for CRISPR decoders):

```bash
cellgemma preprocess --h5ad a549_screen.h5ad --decoder tahoe --control-key treatment \
  --control-value DMSO --layer counts --mode micro --max-profiles 5 --out controls/a549_micro/
```

Other CLI flags include `--use-raw` (read counts from `adata.raw`), `--library-depth` (required for `l1000` and `tisch`), `--seed`, and `--id-prefix`. See `notebooks/03_your_own_control_cells.ipynb` for a complete synthetic walkthrough.

## Interactive Work on a GPU Node

For exploratory analysis, you can run an interactive shell, JupyterLab, or a local OpenAI-compatible vLLM API server inside a `chorus` Slurm job. Always exit or `scancel` interactive jobs when done so the GPU returns to the shared pool.

### Interactive Shell and Python Toolkit

```bash
srun --partition=chorus --gpus=l40s:1 --cpus-per-task=8 --time=04:00:00 --pty bash
cd ~/cellgemma-fh-slurm && source slurm/env.sh && cellgemma_activate
cellgemma predict --decoder k562 --knockdown MYC --replicates 3 --max-new-tokens 1024 --readout GYPB HBZ NPM1
```

Each `cellgemma predict` invocation loads the model fresh (a few minutes). To run multiple predictions against a single loaded model in Python:

```python
import os
from cellgemma_kit import CellGemma, make_backend

cg = CellGemma(make_backend("vllm", model=os.environ["CELLGEMMA_MODEL_DIR"]))
control = cg.control("k562", 0)
for gene in ["MYC", "MAX", "GATA1"]:
    result = cg.predict(cg.knockdown(gene), control, replicates=3, max_new_tokens=1024, seed=1)
    print(gene, result.readout("GYPB"))
```

### JupyterLab via SSH Tunnel

The repository includes three notebooks: `notebooks/01_quickstart.ipynb`, `notebooks/02_virtual_drug_screen.ipynb`, and `notebooks/03_your_own_control_cells.ipynb`.

**SSH tunnel requirement:** JupyterLab binds strictly to the compute node's loopback address (`127.0.0.1`) and must never be exposed on the cluster network. Reaching it from your workstation requires an SSH jump tunnel through a cluster login node to your allocated compute node. Confirm with `scicomp` whether direct SSH from login nodes to your allocated compute nodes is permitted; if not, use an interactive shell or batch jobs instead.
{: .notice--info}

**Step 1: Start the JupyterLab batch job** (1 L40S, 8 CPUs, 4 hours):

```bash
cd ~/cellgemma-fh-slurm
sbatch slurm/jupyter.sbatch
```

**Step 2: Read the private connection file** named in `cellgemma-jupyter-JOBID.out` once the job is running:

```bash
cat ~/cellgemma-jupyter-JOBID.info
```

**Step 3: Open an SSH tunnel** from your workstation (on campus or over VPN) using your login node, the `CELLGEMMA_NODE` value, and `CELLGEMMA_PORT` from the info file:

```bash
read -rp 'Your cluster login (e.g. <HutchNetID>@<login-node>): ' jump
read -rp 'Your allocated compute node (e.g. <HutchNetID>@<CELLGEMMA_NODE>): ' target
read -rp 'CELLGEMMA_PORT from the info file: ' port
ssh -N -o ExitOnForwardFailure=yes -J "$jump" -L "127.0.0.1:18888:127.0.0.1:$port" "$target"
```

**Step 4: Open JupyterLab.** Browse to `http://127.0.0.1:18888/lab` and paste `JUPYTER_TOKEN` from the info file. The notebooks default to `BACKEND = "vllm"` (or set `"transformers"` or `"mock"` in the first cell).

**Step 5: Clean up when finished.** Save your notebooks, close the SSH tunnel (`Ctrl-C`), cancel the job, and delete the info file:

```bash
scancel JOBID
rm ~/cellgemma-jupyter-JOBID.info
```

### OpenAI-Compatible API Server

`slurm/vllm_server.sbatch` launches a loopback-only vLLM OpenAI-compatible server for up to 8 hours, protected by a random API key:

```bash
sbatch slurm/vllm_server.sbatch
cat ~/cellgemma-server-JOBID.info   # node, port, base URL, and API key
```

The simplest way to connect requires no SSH to the compute node — attach a shell directly to the running job via `srun --overlap`:

```bash
srun --jobid=JOBID --overlap --pty bash
cd ~/cellgemma-fh-slurm && source slurm/env.sh && cellgemma_activate
source ~/cellgemma-server-JOBID.info
export NO_PROXY=127.0.0.1 no_proxy=127.0.0.1

# Verify once the server job log reports startup complete
python scripts/smoke_test.py

# Send predictions through the server or benchmark throughput
cellgemma predict --backend openai --decoder k562 --knockdown MYC --replicates 3
python scripts/benchmark_vllm.py --concurrency 1 8 32 64 --max-tokens 1024 --out bench_l40s.json
```

Custom API clients must send exactly one `user` message containing a complete CellGemma prompt along with `"stop_token_ids": [106]`. Cancel the job (`scancel JOBID`) and remove `~/cellgemma-server-JOBID.info` when finished.

## Worked Examples

All examples below are submitted from a login node after loading the environment:

```bash
cd ~/cellgemma-fh-slurm
module purge
source slurm/env.sh && cellgemma_activate
RUNS=/fh/fast/lastname_f/cellgemma/runs/$USER
```

### Drug Mechanism Screen

Fourteen approved drugs across diverse mechanisms (HDAC, MEK, proteasome, BCL-2, CDK4/6, PARP, and others), 10 full-length replicates each, scored on immune genes `CD274` (PD-L1) and `B2M` (~7 minutes per shard including startup):

```bash
slurm/submit_screen.sh --csv examples/screens/drug_screen_example.csv --out $RUNS/drugs \
  --shards 2 --decoder tahoe --replicates 10 --max-new-tokens 8192 --readout "CD274 B2M"

cellgemma screen-status $RUNS/drugs
# Once merged:
python scripts/analyze_screen.py $RUNS/drugs --top 5
```

### CRISPR Knockdowns in K562

Twenty single and two dual knockdowns probing erythroid maturation (`MYC` and `MAX` should rank high for inducing `GYPB` and `HBG2`; ~15 minutes on 1 L40S):

```bash
slurm/submit_screen.sh --csv examples/screens/k562_knockdown_example.csv --out $RUNS/k562_small \
  --shards 1 --decoder k562 --replicates 10 --max-new-tokens 8192 --readout "GYPB HBG2"
```

### Two-Stage Genome-Wide Knockdown Screen

Running 10 full-length replicates across all 18,238 K562 knockdowns takes ~150 GPU-hours. Running two stages captures most hits in ~17 GPU-hours total (~2 hours on 8 GPUs for Stage 1, plus ~18 minutes on 8 GPUs for Stage 2):

```bash
# 1. Pilot timing (20 knockdowns, 1 replicate, full length)
python scripts/make_knockdown_screen.py --decoder k562 --limit 20 --out pilot_k562.csv
slurm/submit_screen.sh --csv pilot_k562.csv --out $RUNS/k562_pilot --shards 1 \
  --decoder k562 --replicates 1 --max-new-tokens 8192 --readout GYPB
# Check measured seconds per perturbation once merged:
python -c "import pandas as pd; print(pd.read_csv('$RUNS/k562_pilot/merged/summary.csv')['seconds_per_perturbation'].median())"

# 2. Stage 1: prepare genome-wide dry run, verify shard runtime, then submit
python scripts/make_knockdown_screen.py --decoder k562 --out genome_wide_k562.csv
slurm/submit_screen.sh --csv genome_wide_k562.csv --out $RUNS/k562_stage1 --shards 8 \
  --decoder k562 --replicates 1 --max-new-tokens 8192 --readout GYPB --no-vectors --dry-run
slurm/submit_screen.sh --resume $RUNS/k562_stage1

# 3. Shortlist top 300 hits by residual once Stage 1 merges
python scripts/analyze_screen.py $RUNS/k562_stage1 --csv stage1_gypb.csv
python - <<'EOF'
import pandas as pd
ids = pd.read_csv("stage1_gypb.csv")["id"].head(300)
pd.DataFrame({"id": ids, "type": "knockdown", "genes": ids.str.removeprefix("kd_")}).to_csv("stage2_k562.csv", index=False)
EOF

# 4. Stage 2: 10 full-length replicates on the 300-gene shortlist
slurm/submit_screen.sh --csv stage2_k562.csv --out $RUNS/k562_stage2 --shards 4 \
  --decoder k562 --replicates 10 --max-new-tokens 8192 --readout GYPB
```

### Dose Response

Evaluate Panobinostat from 10 nM to 5 uM on strong HDAC-inhibitor responders `MDM2` and `CA12` (the default `1024` tokens is sufficient because both genes rank near the top):

```bash
slurm/submit_screen.sh --csv examples/screens/dose_response_example.csv --out $RUNS/dose \
  --shards 1 --replicates 5 --readout "MDM2 CA12"
```

### Testing the Pipeline Without the Model

Pass `--backend mock` to verify CSV formatting, sharding, Slurm submission, and merging in minutes without loading model weights (outputs are synthetic and labeled `mock`):

```bash
slurm/submit_screen.sh --csv examples/screens/drug_screen_example.csv --out $RUNS/mocktest \
  --shards 2 --replicates 2 --backend mock
```

## Command and Script Reference

### Environment Variables (`slurm/env.sh`)

Load with `source slurm/env.sh && cellgemma_activate`. Helper shell functions provided: `cellgemma_activate`, `cellgemma_exec CMD`, and `cellgemma_cli ARGS`.

| Variable | Default | Meaning |
|---|---|---|
| `CELLGEMMA_VENV` | `/fh/fast/CHANGE_ME/...` | Python virtual environment path in lab storage |
| `CELLGEMMA_MODEL_DIR` | `/fh/fast/CHANGE_ME/...` | Downloaded model path in lab storage |
| `CELLGEMMA_BACKEND` | `vllm` | Default backend for `predict`, `screen`, and notebooks |
| `CELLGEMMA_SIF` | Empty | Optional Apptainer `.sif` image path |
| `CELLGEMMA_EXTRA_BINDS` | Empty | Extra comma-separated bind paths for Apptainer |
| `VLLM_CACHE_ROOT`, `HF_HOME` | In `$TMPDIR` | Node-local runtime caches |
| `HF_HUB_OFFLINE` | `1` | Prevents compute nodes from contacting Hugging Face |
| `VLLM_NO_USAGE_STATS`, `DO_NOT_TRACK` | `1` | Disables vLLM telemetry |
| `VLLM_USE_FLASHINFER_SAMPLER` | `0` | Uses vLLM's built-in sampler (avoids `nvcc` header mismatch) |
| `CELLGEMMA_REPO` | Repository checkout | Path where job scripts locate the repository |

### Slurm Job Scripts (`slurm/`)

Override any `#SBATCH` resource directive on the command line (for example, `sbatch --time=08:00:00 slurm/predict_one.sbatch`).

| Script | Target Resources | Purpose |
|---|---|---|
| `setup.sh [--yes]` | Login node or `campus-new` CPU job | Installs environment and downloads model |
| `submit_screen.sh` | Login node | Validates, shards, submits, and `--resume`s screens |
| `screen_task.sbatch RUN_DIR` | `chorus`, 1 L40S, 8 CPUs, 24 h | Runs one shard of a screen array job |
| `merge_screen.sbatch RUN_DIR` | `campus-new`, 2 CPUs, 2 h | Merges completed shards into `RUN_DIR/merged` |
| `predict_one.sbatch` | `chorus`, 1 L40S, 1 h | Single prediction written to JSON |
| `preprocess_control.sbatch` | `campus-new`, 4 CPUs, 2 h | Builds a control profile JSON from an `.h5ad` file |
| `jupyter.sbatch` | `chorus`, 1 L40S, 4 h | Loopback-only JupyterLab server |
| `vllm_server.sbatch` | `chorus`, 1 L40S, 8 h | Loopback-only vLLM OpenAI-compatible API server |
| `build_apptainer.sh PATH.sif` | Login node | Pulls the optional vLLM Apptainer container image |

### The `cellgemma` CLI

Run `cellgemma COMMAND --help` for full flags.

| Command | GPU Required | Purpose |
|---|---|---|
| `cellgemma info [--controls]` | No | Lists all 13 decoders (and bundled control cells) |
| `cellgemma kg GENE` | No | Prints a gene's knowledge-graph sentence |
| `cellgemma prompt ...` | No | Prints the formatted prompt for a perturbation and control |
| `cellgemma smiles NAME ...` | No | Queries PubChem and prints RDKit canonical SMILES |
| `cellgemma predict ...` | Yes | Predicts one perturbation |
| `cellgemma screen --check ...` | No | Validates CSV, decoder, control profile, and readout genes |
| `cellgemma screen ...` | Yes | Runs or resumes a screen in one process |
| `cellgemma shard CSV --shards N --out DIR` | No | Splits a CSV into array shards |
| `cellgemma merge-screens --out DIR [--readout G ...] -- SHARD_DIR ...` | No | Merges completed shards |
| `cellgemma screen-status RUN_DIR [--json \| --incomplete] [--require-complete]` | No | Reports per-task completion status |
| `cellgemma preprocess ...` | No | Builds control profiles from `.h5ad` raw counts |

### Helper Scripts (`scripts/`)

| Script | Purpose |
|---|---|
| `linux_gpu.py check \| setup \| verify` | System requirements check, environment setup, and GPU verification |
| `make_knockdown_screen.py --decoder D --out CSV [--limit N] [--genes-file F]` | Builds knockdown or activation screen CSVs |
| `analyze_screen.py RUN_DIR [--readout G ...] [--top N] [--csv OUT]` | Summarizes run quality and ranks top hits after merging |
| `download_model.py --local-dir DIR [--helpers-only]` | Downloads the pinned model revision (called by `setup.sh`) |
| `smoke_test.py [--base-url URL]` | End-to-end check against a running vLLM server |
| `benchmark_vllm.py --concurrency 1 8 32 --out FILE` | Measures server throughput across concurrency levels |

### Python Toolkit

```python
from cellgemma_kit import CellGemma, make_backend
from cellgemma_kit.screen import run_screen, load_vectors, screen_status

cg = CellGemma(make_backend("vllm", model="/fh/fast/lastname_f/cellgemma/models/cellgemma-e4b"))
control = cg.control("tahoe", 0)  # bundled A549 cell 0
# Or load a custom profile:
# from cellgemma_kit.controls import ControlProfile
# control = ControlProfile.load("profile.json", cg.store)

pert = cg.drug("Panobinostat", "Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1", 0.5)
result = cg.predict(pert, control, replicates=3, max_new_tokens=1024, seed=42)
result.to_dataframe(top=15)
result.readout("MDM2")

vorinostat = cg.drug("Vorinostat", "O=C(CCCCCCC(=O)Nc1ccccc1)NO", 0.5)
results = cg.predict_many([pert, vorinostat], control, replicates=3)
```

Additional constructors: `cg.knockdown("MYC", "MAX")`, `cg.activation(...)`, `cg.cytokine("IFNG")`, `cg.clinical("anti-PD-1")`, `cg.raw(text)`, and `cg.from_spec(row)`.

## Troubleshooting

Always check the failing step's log first (`setup-JOBID.out`, the verification report folder, or `RUN_DIR/logs/`).

### Setup Issues

| Symptom | Cause and Fix |
|---|---|
| `Set CELLGEMMA_VENV to a folder you can write` | `CHANGE_ME` placeholders remain; export `CELLGEMMA_VENV` and `CELLGEMMA_MODEL_DIR` in `~/.bashrc` or edit `slurm/env.sh` |
| `env: 'uv': No such file or directory` | `uv` was just installed; run `source ~/.local/bin/env` or open a new shell |
| `Not enough disk space` | Target lab storage volume has less than 31 GB free; free space or select another volume |
| `Run setup in a terminal to confirm, or add --yes` | Running `setup.sh` non-interactively requires `--yes` |
| `Refusing to download over unrecognized files` / `Different checkpoint revision` | Target `CELLGEMMA_MODEL_DIR` contains unrelated files or another revision; choose a new empty directory |
| `... you cannot write to it. Ask its owner` | Shared installation owned by a labmate; ask them to re-run `slurm/setup.sh`, or point `CELLGEMMA_VENV` to your own path |
| `bad interpreter` in a shared environment | Environment references a Python binary in someone's home folder; recreate with `slurm/setup.sh` |
| Download stalls or home quota exceeded | Re-run `slurm/setup.sh` (it resumes) or submit as a `campus-new` batch job; keep caches and runs in lab storage |

### GPU Check and Job Issues

| Symptom | Cause and Fix |
|---|---|
| `No Python environment at ...` | Run `slurm/setup.sh` or export the correct `CELLGEMMA_VENV` |
| `check` reports a GeForce GPU or unsupported compute capability | Job is not on `chorus`; request `--partition=chorus --gpus=l40s:1` |
| Driver older than R580, or CUDA `no kernel image` / `driver version is insufficient` | Node driver does not support CUDA 13 wheels; contact `scicomp` |
| CUDA out of memory | Another process is sharing the GPU or `--gpu-memory-utilization` is too high; confirm the job has exclusive use of the allocated L40S |
| Empty output or `Backend returned no valid signed genes` | Model ran in FP16 or with a bad prompt template; run `python scripts/linux_gpu.py verify` |
| `transformers` passes, but `vllm`/`server` fails with `Engine core initialization failed` | Inspect earlier errors in the verification log (see next two rows) |
| `CUDA compiler and CUDA toolkit headers are incompatible` or `Ninja build failed` from `flashinfer` | FlashInfer attempted to compile CUDA kernels with `nvcc`. This repository disables it via `VLLM_USE_FLASHINFER_SAMPLER=0`; run `git pull` and do not override it to `1` |
| `Failed to find C compiler` (`NO  C compiler`) | vLLM/Triton needs `gcc` or `clang` on the GPU node; check `which gcc`, load a compiler module (`module avail GCC`), or contact `scicomp` |
| First job on a node starts slowly | Expected (~4 minutes) while vLLM compiles GPU kernels into `$TMPDIR` |
| Module conflicts or shared-library errors | Run `module purge` before submitting; the CellGemma scripts require no environment modules |

### Screen Issues

| Symptom | Cause and Fix |
|---|---|
| `Screen check failed: decoder tahoe expects drug perturbations` | Pass the decoder matching your CSV (e.g., `--decoder k562` for knockdowns) |
| `Screen check failed: FILE line N ...` | Fix the reported row (unknown gene, missing knowledge-graph sentence, missing SMILES) |
| `Readout genes not in the ... gene list` | Use uppercase HGNC symbols present in the chosen decoder |
| `Duplicate perturbation ids` | Assign a unique `id` to every row, especially repeated drugs at multiple doses |
| `already exists and is not empty` | Choose a fresh `--out` directory or pass `--resume` |
| Jobs stay pending (`PD`) | Run `squeue -j JOBID -o "%.18i %.9T %.30r"`; fewer shards or shorter wall-time requests often schedule sooner on `chorus` |
| Merge log says `Not merging` | At least one shard failed or timed out; inspect `logs/`, resolve any error, then run `slurm/submit_screen.sh --resume RUN_DIR` |
| `--resume` says jobs are still active | Wait for them to finish or `scancel` them first |
| `Incompatible screen inputs or settings` / `Inconsistent replicate file` | Do not mix settings across resumes; keep the old folder for reference and start a clean `--out` directory |

### Interactive Work and Results Issues

| Symptom | Cause and Fix |
|---|---|
| SSH tunnel to compute node fails | Direct SSH to compute nodes may be restricted; use `srun --jobid=JOBID --overlap --pty bash` or batch jobs |
| `smoke_test.py` cannot connect | Server is still loading, or a web proxy intercepted loopback traffic (`export NO_PROXY=127.0.0.1 no_proxy=127.0.0.1`) |
| `400 ... CellGemma is not a chat model` | Send one `user` message with a full CellGemma prompt (no system prompt or multi-turn history) |
| Prompt is not 4,128 tokens in smoke test | Server started without `vllm/cellgemma_chat_template.jinja`; launch via `slurm/vllm_server.sbatch` |
| Readout gene is `baseline_only` or `frac_truncated` is near `1` | Increase `--max-new-tokens` (up to `8192`) so lower-ranked genes are emitted |
| Z-scores are blank | Single-replicate runs have no variance; run multiple replicates |

### Getting Help

For cluster issues (accounts, `chorus` access, drivers, or storage), contact Scientific Computing (`scicomp`). When reporting issues with the scripts or toolkit on [FredHutch/cellgemma-fh-slurm](https://github.com/FredHutch/cellgemma-fh-slurm/issues), include the command you ran, the relevant job log or verification folder, and the output of:

```bash
cd ~/cellgemma-fh-slurm && git log -1 --oneline
source slurm/env.sh && cellgemma_activate && python scripts/linux_gpu.py check
```

## Status, Pinned Versions, and References

### Cluster Testing Status

As of December 2026:

| Workflow Path | Verified on Cluster | Notes |
|---|---|---|
| One-time setup (`slurm/setup.sh`) | Yes | Shared lab installation in `/fh/fast` |
| GPU check and verification (`linux_gpu.py check`, `verify`) | Yes | Passed all four checks on a `chorus` L40S node (driver 595.91.07) |
| Batch screen (`submit_screen.sh`, array, merge, `screen-status`, `analyze_screen.py`) | Yes | 14-drug example tested at 1,024 and 8,192 tokens |
| Resuming unfinished tasks (`--resume`) | Not yet | Verified with simulated `sbatch` unit tests |
| Single prediction (`slurm/predict_one.sbatch`) | Not yet | Uses the same engine and CLI as screen tasks |
| Custom `.h5ad` preprocessing (`slurm/preprocess_control.sbatch`) | Not yet | Verified locally in unit tests |
| JupyterLab and API server jobs / SSH tunnels | Not yet | Server passed inside `verify`; SSH tunnels depend on site policy |
| Apptainer container path | Not yet | Optional alternative to the virtual environment |

Run a small pilot with your own settings before launching large screens.

### Pinned Software and Model Versions

| Component | Pinned Version |
|---|---|
| Model | `google/cellgemma-e4b`, revision `6212145e0131d3744171739ea5232afc6aaa7c76` |
| Python | 3.12 (`uv` standalone build) |
| vLLM | 0.34.0 |
| PyTorch | 2.14.0 (CUDA 13 wheels; requires NVIDIA driver R580+) |
| Transformers | 5.22.2 |
| Full lockfile | `requirements/linux-cuda13-py312.txt` |

### Sources and Licenses

- **Repository:** [FredHutch/cellgemma-fh-slurm](https://github.com/FredHutch/cellgemma-fh-slurm) (Apache 2.0)
- **Google DeepMind CellGemma:** [Overview](https://deepmind.google/models/gemma/cellgemma/), [Model card (`google/cellgemma-e4b`, Apache 2.0)](https://huggingface.co/google/cellgemma-e4b), [Technical report (PDF)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf), and [Inference guide](https://gemma.ai/models/cellgemma/inference/)
- **Community field guide:** [ghchinoy/cellgemma](https://github.com/ghchinoy/cellgemma)
- **vLLM:** [Documentation](https://docs.vllm.ai/) and [Gemma 4 recipe](https://docs.vllm.ai/projects/recipes/en/latest/Google/Gemma4.html)
- **Related SciWiki guides:** [Computing with GPUs](/scicomputing/compute_gpu/), [Cluster Partitions](/compdemos/gizmo_partition_index/), [Computing Job Management](/scicomputing/compute_jobs/), [Guidelines for AI Use on Fred Hutch HPC](/scicomputing/ai_on_fh_hpc/), and [Using Apptainer Containers](/compdemos/Apptainer/)
- **Chemical tooling:** [PubChem PUG REST](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest) and [RDKit](https://www.rdkit.org)
