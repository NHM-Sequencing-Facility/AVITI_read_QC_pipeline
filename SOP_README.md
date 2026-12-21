---
title: "SOP: Running the AVITI Read QC Pipeline"
author: "Dan Parsons @NHMUK"
date: "`01.10.2026`"
---

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 01.10.2026 | Dan Parsons | Original SOP |
| 1.1 | 21.12.2026 | Sophia Reinisch | Updated to match current pipeline |

## Overview

This SOP describes how to configure and run `AVITI_read_QC_pipeline` on the HPC for one AVITI24 run, or for several runs whose samples are being merged. The pipeline merges lane replicates, runs falco (FastQC), fastp trimming and seqkit stats, and gathers the results into a fastp summary CSV and a MultiQC report. It can also align reads to a reference genome and report mapping statistics.

For a description of each pipeline step, every configuration option and the full output tree, see the [README](README.md).

Hands-on time is about 10 minutes. The pipeline itself takes roughly 1–5 hours without mapping; reference mapping adds hours per sample.

**Prerequisites:** conda must be installed, this repository must be cloned on the HPC, and bases2fastq must have finished for the run.

---

## Step 1 - Locate your inputs

Find the bases2fastq output directory for the run. The pipeline needs the run's `RunManifest.csv` and the `Samples/` directory that contains the per-sample FASTQ files. These must sit side by side in the same directory, as bases2fastq writes them:

```
<bases2fastq_output>/
├── RunManifest.csv
└── Samples/
```

The pipeline finds `Samples/` from the location of `RunManifest.csv`, so there is no separate setting for it. If the files have been moved apart, point the pipeline at a copy where they are still together.

Each FASTQ file name must start with the sample's `SampleName` from the manifest, followed by an underscore, for example `Pan1_R1.fastq.gz` and `Pan1_R2.fastq.gz`. The README's [Input layout](README.md#input-layout) section gives the exact matching rules.

PhiX entries and Unassigned reads are excluded automatically.

---

## Step 2 - Create and activate the conda environment

This only needs doing once per installation. Skip it if the environment already exists.

```bash
# Create the environment from the provided YAML
conda env create -f aviti_read_qc_pipeline.yaml

# Activate it
conda activate aviti_read_qc_pipeline

# Verify a key dependency
snakemake --version   # expected: 9.9.0
```

If you created the environment from an earlier release and intend to use reference mapping, update it, as `bwa` and `samtools` were added later:

```bash
conda env update -f aviti_read_qc_pipeline.yaml --prune
```

---

## Step 3 - Configure the run

Open `config/config.yaml` and set the following:

| Parameter | What to set |
|---|---|
| `run_name` | A unique name for this run. It is used in output file names. |
| `run_manifest` | The full path to the run's `RunManifest.csv`. |
| `output_dir` | Where the outputs should be written. It is created if it does not exist. |
| `additional_run_manifests` | `[]` for a single run, or the paths to the other runs' manifests when merging runs. The template contains a placeholder path, which must be replaced or removed or the pipeline will stop with an error. |
| `lane_merge.enabled` | `true` if any sample was sequenced on both lanes, or if you are merging runs. The template ships with `false`. |
| `mapping.enabled` | `false` unless you need reference mapping. If you set it to `true`, also set `mapping.reference` (see [Reference mapping](README.md#reference-mapping) in the README). |

The fastp defaults are appropriate for most AVITI runs, so only change them if you have a reason to (see the README's [parameter tables](README.md#key-parameters-in-configconfigyaml)). Check that each `partition:` under `rules:` is a SLURM partition you have access to.

Finally, open `run_pipeline.sh` and make sure the `source` line points to your own `conda.sh`.

---

## Step 4 - Dry run (optional: recommended the first time you run the pipeline)

A dry run makes Snakemake read the config and manifest and work out every job it would run, then stop without submitting anything. It catches configuration mistakes in seconds, before any jobs are queued. Run it from the repository root:

```bash
conda activate aviti_read_qc_pipeline
snakemake -n --snakefile workflow/Snakefile --configfile config/config.yaml
```

The output should contain no `ERROR:` lines; if it does, see [Troubleshooting](#troubleshooting). The `Samples to process` count should match the number of samples you expect, and `Samples skipped` should normally list only PhiX.

The dry run also writes `<output_dir>/logs/sample_manifest.log`. Open it and check that the warnings section reads `[WARNINGS] None`. If there are warnings, read them and check how the samples were grouped. If unrelated samples have been merged together, review the Index1 + Index2 pairs in `RunManifest.csv`.

In the same log, look at `N lanes` for each sample. If any sample has 2 or more lanes, `lane_merge.enabled` must be `true`. The dry run does not catch this; the job would only fail once the pipeline is running.

---

## Step 5 - Submit to SLURM

From the repository root, submit the pipeline. It must be submitted from the root because `run_pipeline.sh` uses relative paths.

```bash
sbatch run_pipeline.sh
```

Monitor job progress with:

```bash
squeue -u $USER
```

The main job, `aviti_read_qc_pipeline`, submits a separate SLURM job for each step of each sample. Its own log is written to `aviti_read_qc_pipeline_<jobid>.err` in the repository root. Each step writes its logs to `<output_dir>/logs/<step>/`; if a job fails, check the relevant log there first.

---

## Step 6 - Review outputs

Once the pipeline completes, check the following.

**SLURM run log:** `aviti_read_qc_pipeline_<jobid>.err` in the repository root. The end of the file should show `N of N steps (100%) done`.

**MultiQC report:** `<output_dir>/multiqc_report/<run_name>_multiqc_report.html`. Open it in a browser and confirm it loads without errors and includes every sample.

**fastp summary CSV:** `<output_dir>/02_fastp/<run_name>_fastp_summary.csv`. It should have one row per sample. A `status` of `empty_input` means that sample had no usable reads and should be followed up.

**Mapping summary (only if mapping was enabled):** `<output_dir>/05_mapping/<run_name>_flagstat_summary.tsv`. It should have one row per sample.

---

## Step 7 - Archive

Once the outputs have been checked, compress the output directory, check the archive is readable, and copy it to project storage:

```bash
# Compress the output directory into a gzipped tarball
tar czf <run_name>.tar.gz -C <parent_of_output_dir> <output_dir_name>

# Check the archive can be read
tar tzf <run_name>.tar.gz > /dev/null && echo "archive OK"

# Transfer to the appropriate project storage (update the path as needed)
cp <run_name>.tar.gz /path/to/project/storage/
```

Only delete the working copy once the archive has been checked and copied.

---

## Troubleshooting

| Message or symptom | Likely cause and fix |
|---|---|
| `Missing required config keys: run_manifest, output_dir, run_name` | `--configfile config/config.yaml` was left off the snakemake command. |
| `additional_run_manifests entry not found` | The template's placeholder path is still there. Replace it, or set `additional_run_manifests: []`. |
| `additional_run_manifests is set but lane_merge.enabled is false` | Set `lane_merge.enabled: true`. |
| `has N lanes but lane_merge is disabled` (in a `lane_merge` log) | Set `lane_merge.enabled: true` and resubmit. |
| `Expected Samples/ directory not found` | `Samples/` is not next to `RunManifest.csv`. Point `run_manifest` at the bases2fastq output directory. |
| A sample is listed as skipped with `No FASTQ files found` | Its FASTQ file names do not start with `<SampleName>_`. |
| Unrelated samples merged together | Two samples share an Index1 + Index2 pair in `RunManifest.csv`. |
| `Nothing to be done`, or 0 jobs | The outputs already exist. Use a new `output_dir` or `run_name`. |
| conda activation fails in the SLURM job | The `source` line in `run_pipeline.sh` points to the wrong `conda.sh`. |
| `LockException` | A previous run was killed. `run_pipeline.sh` unlocks the directory automatically, so simply resubmit. |
| A step failed | Check `<output_dir>/logs/<step>/<sample>.err`, fix the cause and resubmit. Steps that already finished are not rerun. |
| Problems with mapping (BWA index, walltime, scratch space) | See [Reference mapping](README.md#reference-mapping) in the README. |
