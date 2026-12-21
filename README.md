<img width="300" height="150" alt="NHM_logo_new" src="https://github.com/user-attachments/assets/7d72e101-621a-4b3b-9d28-2bb7e5e2a085" />

# AVITI_read_QC_pipeline
 
A Snakemake pipeline for QC of raw, basecalled and demultiplexed AVITI24 sequence data, written for the MBL/SeqFac team @NHMUK.
 
The pipeline parses one or more AVITI24 `RunManifest.csv` files and their sibling `Samples/` directories, concatenates lane replicates (where required), runs pre-QC falco (FastQC-compatible), fastp adapter trimming and quality filtering, post-QC falco, and seqkit stats. It then produces a per-run fastp summary CSV and aggregates everything into a single MultiQC report. PhiX entries are excluded automatically.

Optionally, the trimmed reads can also be mapped to a reference genome with BWA-MEM. Each sample then gets `samtools flagstat` mapping statistics, a per-contig `samtools coverage` summary, and a sliding-window mean-depth table whose window size is chosen from the reference length (e.g. nuclear genome, mitogenome or single gene). These are compiled into a per-run summary and added to the MultiQC report.
 
---

## Dependencies & installation
1. Clone this repository.
2. Install all necessary dependencies listed in `aviti_read_qc_pipeline.yaml` provided in this repository, using the following commands:
```
# conda must be installed first
conda env create -f aviti_read_qc_pipeline.yaml

# Check the environment was successfully created
conda activate aviti_read_qc_pipeline
```

**Core dependencies:**
| Tool | Version |
|------|---------|
| python | 3.12 |
| snakemake | 9.9.0 |
| snakemake-executor-plugin-slurm | 1.6.1 |
| fastp | 1.3.1 |
| falco | 1.2.5 |
| multiqc | 1.33 |
| seqkit | 2.13.0 |
| zip | 3.0 |
| bwa | 0.7.19 |
| samtools | 1.23.1 |

`bwa` and `samtools` are used only by the optional reference-mapping stage (`mapping.enabled: true`).
 
3. You are now ready to configure and run the pipeline (see below).

---

## Quick start
 
1. Follow the installation and conda environment creation steps above.
2. Populate `config/config.yaml` with the required run parameters and paths (see [Key parameters](#key-parameters-in-configconfigyaml) below). Two template values need attention on every run:
   - `additional_run_manifests` ships with a placeholder path. Set it to `[]` unless you are merging runs, or the pipeline exits with `additional_run_manifests entry not found`.
   - `lane_merge.enabled` ships as `false`. Set it to `true` if any sample was sequenced on both lanes, or if you list `additional_run_manifests`.
3. Edit the conda `source` line in `run_pipeline.sh` to point to your `conda.sh` (and the `--configfile` path, if you are not using `config/config.yaml`).
4. From the repository root, run `sbatch run_pipeline.sh` to submit all jobs to a SLURM HPC cluster. `run_pipeline.sh` uses relative paths, so it must be submitted from the repository root.
> **A step-by-step SOP for running the pipeline can be found [here](https://github.com/NHM-Sequencing-Facility/AVITI_read_QC_pipeline/blob/main/SOP_README.md).**

### Input layout
The pipeline expects the standard bases2fastq output layout: the `Samples/` directory must sit **next to** `RunManifest.csv` (there is no separate `samples_dir` setting).
```
<bases2fastq_output>/
├── RunManifest.csv
└── Samples/          # searched recursively for *.fastq.gz
    └── ...
```
FASTQ files are matched to manifest `SampleName`s by filename: `{SampleName}_*R1*.fastq.gz` and `{SampleName}_*R2*.fastq.gz` (e.g. `Pan1_R1.fastq.gz` or `Pan1_S1_L001_R1_001.fastq.gz`). The underscore after the name is required, so `Pan1` never matches `Pan1a`'s files. Only samples listed in the manifest are processed, so `Unassigned` reads are never picked up. If the same filename occurs twice under `Samples/`, the first one found is used and a warning is printed.

---

## Workflow overview
The pipeline comprises the following main steps:
1. **Manifest parsing** — One or more `RunManifest.csv` files are parsed, extracting the `[SETTINGS]` and `[SAMPLES]` blocks and skipping PhiX entries. The `Samples/` directory is derived automatically from each manifest's location; no separate `samples_dir` config key is required. FASTQ files are indexed in a single recursive pass rather than per-sample glob calls (important for performance on networked HPC filesystems).
2. **Sample grouping** — Samples are grouped by matching `Index1 + Index2` pair to identify lane replicates. When `additional_run_manifests` are provided, samples appearing in more than one run have their FASTQ file lists merged across runs. Settings blocks from all manifests are compared and the pipeline exits with a clear diff if any key differs. A summary is written to `{output_dir}/logs/sample_manifest.log` every time the Snakefile is parsed.
3. **Rule 1 — `lane_merge`** — Lane replicates are concatenated into a single R1/R2 pair per sample (calls `workflow/scripts/lane_merge.py`). Single-lane samples are copied directly. When `lane_merge.enabled: false`, single-lane samples are symlinked instead of copied; multi-lane samples raise an error (merging is required and cannot be skipped). Empty inputs produce placeholder files that propagate gracefully through all downstream rules.
4. **Rule 2 — `pre_fastqc`** — Runs falco on the merged R1 and R2 reads, writing HTML/data/summary files and zip archives to `01_pre_qc/{sample}/` for MultiQC.
5. **Rule 3 — `fastp`** — Trims adapters, filters by quality and length, and (by default, `dedup: true`) removes duplicate read pairs. Poly-G and poly-X tail trimming and overlap-based base correction are optional. Trimmed reads and HTML/JSON reports are written to `02_fastp/{sample}/`. `dedup` removes duplicate read *pairs* on untrimmed sequence; see the notes on the duplication columns in the MultiQC report for how this differs from falco's per-read duplication estimate.
6. **Rule 4 — `post_fastqc`** — Repeats falco QC on the fastp-trimmed reads, writing to `03_post_qc/{sample}/`.
7. **Rule 5 — `seqkit_stats`** — Runs `seqkit stats --all --tabular` on both trimmed R1 and R2, writing a tab-separated stats file to `04_seqkit/{sample}/{sample}_seqkit_stats.txt`.
8. **Rules 5a–5d — `bwa_index`, `reference_mapping`, `reference_coverage`, `mapping_summary`** *(optional)* — Only present when `mapping.enabled: true`. Aligns each sample's trimmed reads to a reference genome with BWA-MEM (tagged with `@RG ID/SM`), builds the BWA index first if it is missing, writes a sorted, indexed BAM and computes `samtools flagstat` into `05_mapping/{sample}/{sample}.flagstat`. `reference_coverage` runs `samtools coverage` (per-contig summary) and `samtools bedcov` over sliding windows whose size is chosen from the reference length. `mapping_summary` compiles all per-sample reports into `05_mapping/{run_name}_flagstat_summary.tsv` (calls `workflow/scripts/parse_flagstat.py`). See [Reference mapping](#reference-mapping).
9. **Rule 6 — `fastp_summary`** — Walks `02_fastp/`, finds all per-sample JSON reports, and compiles them into a single CSV at `02_fastp/{run_name}_fastp_summary.csv`. Also writes `{run_name}_general_stats_mqc.yaml`, which injects accurate raw and final read/base counts (from `summary.before_filtering` and `summary.after_filtering`) into the MultiQC General Statistics table — correcting for the fastp module's default use of `filtering_result.passed_filter_reads`, which is measured before deduplication (calls `workflow/scripts/parse_fastp_stats.py`). Every sample gets a row: samples with no usable reads are recorded as zero with `status: empty_input`, rather than being omitted. A fastp JSON that exists but cannot be parsed fails the rule, since that means fastp itself did not finish.
10. **Rule 7 — `multiqc`** — Searches `01_pre_qc/`, `02_fastp/`, `03_post_qc/`, `04_seqkit/` (and `05_mapping/` when mapping is enabled), and aggregates all falco zips, fastp JSONs, seqkit stats files, samtools flagstat and coverage reports, and the custom general-stats YAML into a single HTML report in `multiqc_report/`.


<div align="center">
  <img width="384" height="546" src="https://github.com/user-attachments/assets/42288bdb-5083-407f-bec8-d51e8da3867a">
</div>



### Sample grouping and lane concatenation
Samples are grouped by matching `Index1 + Index2` pairs listed in the `RunManifest.csv`. Samples sharing the same index pair (i.e. the same library sequenced across multiple lanes) are concatenated before QC. A name-based validation layer checks that grouped sample names share a common prefix; a warning is written to `sample_manifest.log` if this looks suspicious, but the pipeline does not fail.
 
The base sample name used for output files is derived from the longest common prefix (LCP) of the grouped sample names, with trailing non-alphanumeric characters stripped. Examples:
 
| Grouped names | Base name |
|---|---|
| Pan1, Pan1a | Pan1 |
| Pan10, Pan10a | Pan10 |
| AMB04_A07 | AMB04_A07 |
| BGE_0001_A1_1, BGE_0001_A1_2, BGE_0001_A1_3 | BGE_0001_A1 |


### Cross-run merging
When `additional_run_manifests` (in the `config.yaml`) is populated, the pipeline merges FASTQ file lists for samples that appear in more than one run. The `[SETTINGS]` blocks from all manifests must be identical; any mismatch causes a hard exit with a diff of the conflicting keys. Samples present in only one run are included as-is. Cross-run merging always requires `lane_merge.enabled: true`, since merged samples will by definition have more than one input file per read direction.

Samples are matched across runs by their derived base name (longest common prefix of per-lane `SampleName` values sharing the same index pair). If the same biological sample has **different names** across runs (e.g. due to differing lane/position prefixes), use the optional `sample_aliases` block to map a single canonical output name to all of its per-run variants:

```yaml
sample_aliases:
  CanonicalOutputName:
    - run1_sample_name
    - run3_sample_name
```

Each key becomes the sample name used throughout all outputs. Samples not listed in `sample_aliases` are unaffected. If a listed variant is absent from every manifest, a warning is written to `logs/sample_manifest.log` (not a hard error). Output names may contain letters, digits, hyphens, underscores, and dots; avoid spaces, slashes, and shell metacharacters.


### Reference mapping
Optional, off by default. Each sample's fastp-trimmed reads are aligned with `bwa mem`, read groups are tagged `@RG ID:{sample} SM:{sample} PL:ILLUMINA`, and `samtools flagstat` produces `05_mapping/{sample}/{sample}.flagstat`. Those per-sample reports are compiled into `05_mapping/{run_name}_flagstat_summary.tsv` and are also picked up natively by MultiQC, which adds a Samtools Flagstat section and mapping columns to the General Statistics table.

**Coverage:** `reference_coverage` writes two files per sample:
- `{sample}.coverage_summary.txt` — `samtools coverage` per-contig table (reads, covered bases, % breadth, mean depth, mean base/mapping quality). MultiQC picks this up in its Samtools section.
- `{sample}.sliding_window_coverage.tsv` — mean depth (`chrom start end mean_depth`) in fixed-size windows, from `samtools bedcov`. The window size is chosen once per run from the **total** reference length (sum of all contigs): ≥ 1 Mb (nuclear genome) → 10,000 bp; 5 kb – 1 Mb (mitogenome, plastome) → 1,000 bp; < 5 kb (single gene, e.g. COI) → 3 bp. Set `mapping.coverage_window_size` to force a fixed size. The total length and chosen size are recorded in `logs/reference_coverage/{sample}.out`.

**`keep_bam`:** Coverage needs a coordinate-sorted, indexed BAM, so `{sample}.sorted.bam` plus its index are always written. With the default (`false`) they are Snakemake `temp()` files and are deleted automatically once coverage has run for that sample; setting it `true` retains them. Note that each sample's BAM (tens of GB at typical AVITI depths) exists on disk until its coverage job finishes, so allow scratch space for the number of samples mapped concurrently.

**BWA index:** The index is built automatically if its files are missing next to the reference FASTA, which needs a writable reference directory. For a read-only or shared reference, build it yourself first with `bwa index /path/to/reference.fasta`. An existing index is never rebuilt, even if the FASTA's timestamp is newer. Note the flagstat files are in samtools' **default** output format, not `-O tsv`. MultiQC identifies flagstat reports by matching the string `in total (QC-passed reads + QC-failed reads)`.

## Key parameters in `config/config.yaml`
**General**
| Parameter | Description |
|---|---|
| `run_name` | Unique identifier for this run, used in output filenames and the MultiQC report title |
| `run_manifest` | Path to the primary `RunManifest.csv`. The sibling `Samples/` directory is derived automatically from this path |
| `additional_run_manifests` | Optional list of additional `RunManifest.csv` paths for cross-run sample merging. Requires `lane_merge.enabled: true`. Every path must exist: the template's placeholder entry must be replaced, or the value set to `[]` |
| `sample_aliases` | Optional mapping of canonical output name → list of per-run sample name variants. Use when the same biological sample has different names across runs. Unmatched variants produce a warning, not an error |
| `output_dir` | Directory where all pipeline outputs will be written (created if absent) |
 
**Lane merge** 
| Parameter | Description | Default |
|---|---|---|
| `lane_merge.enabled` | If `true`, concatenate multi-lane samples. If `false`, symlink single-lane samples through without copying; multi-lane samples raise an error when their `lane_merge` job runs (check `N lanes` in `sample_manifest.log`). Must be `true` if `additional_run_manifests` is set | `true` if omitted (the template sets `false`) |
 
**fastp**
| Parameter | Description | Default |
|---|---|---|
| `adapter_r1` | Adapter sequence for R1 reads | Illumina TruSeq R1 |
| `adapter_r2` | Adapter sequence for R2 reads | Illumina TruSeq R2 |
| `qualified_quality_phred` | Phred score threshold; bases below this are considered unqualified | `15` |
| `unqualified_percent_limit` | Maximum % of unqualified bases per read before the read is discarded | `40` |
| `min_length` | Minimum read length after trimming; shorter reads are discarded | `15` |
| `dedup` | Remove PCR/optical duplicate read pairs | `true` |
| `trim_poly_g` | Trim poly-G tails (recommended for two-colour Illumina/AVITI chemistry) | `true` |
| `trim_poly_x` | Trim poly-X (e.g. poly-A) tails. Applied after poly-G trimming if both are enabled | `false` |
| `correction` | Overlap-based base correction for paired-end reads (overlap_len_require 30, overlap_diff_limit 5, overlap_diff_percent_limit 20%) | `false` |
| `extra_args` | Any additional fastp arguments as a raw string | `""` |
 
**Falco (pre & post QC)**
| Parameter | Description | Default |
|---|---|---|
| `falco.extra_args` | Any additional falco arguments as a raw string (applied to both pre- and post-QC falco runs) | `""` |

**Reference mapping (optional)**
| Parameter | Description | Default |
|---|---|---|
| `mapping.enabled` | Align reads to a reference and report mapping stats. When `false`, no mapping jobs are added to the workflow | `false` |
| `mapping.reference` | Path to the reference genome FASTA. Required when `enabled: true`. BWA-indexed automatically if the index is absent (needs a writable reference directory) | `""` |
| `mapping.keep_bam` | Retain the coordinate-sorted, indexed BAM per sample. A BAM is always written for coverage; `false` deletes it once coverage has run, `true` keeps it (tens of GB per sample) | `false` |
| `mapping.coverage_window_size` | Sliding-window size (bp) for `{sample}.sliding_window_coverage.tsv`. `null` chooses it from the total reference length (≥ 1 Mb → 10,000; 5 kb – 1 Mb → 1,000; < 5 kb → 3); a positive integer forces a fixed size | `null` |

**MultiQC**
| Parameter | Description | Default |
|---|---|---|
| `multiqc.extra_args` | Any additional MultiQC arguments as a raw string | `""` |
 
**Resource allocation (`rules`)**
Each rule block accepts `mem_mb`, `threads`, and `partition` (SLURM partition name). The values below are those in the template `config/config.yaml`. Memory is scaled by retry attempt number on failure (up to the configured `retries` count per rule).
| Rule | Default mem_mb | Default threads |
|---|---|---|
| `lane_merge` | 16384 | 8 |
| `fastqc` (pre & post) | 16384 | 8 |
| `fastp` | 16384 | 8 |
| `seqkit` | 16384 | 8 |
| `multiqc` | 16384 | 2 |
| `mapping` | 32768 | 8 |
| `coverage` *(optional)* | 8192 | 1 |

`mapping` is only used when `mapping.enabled: true`, and is deliberately larger than the others because BWA-MEM holds the whole reference index in memory. The `lane_merge`, `fastqc`, `fastp`, `seqkit`, `multiqc` and `mapping` blocks are all required (the pipeline exits with an error if any is missing, even when mapping is disabled). `coverage` is used by `reference_coverage` and is optional; if omitted it defaults to 8 GB / 1 thread on the `mapping` partition.


---

## Output directory structure
<details>
<summary><b>Full directory tree</b></summary>

```
output_dir/
├── 00_lane_merge/              # Per-sample lane-concatenated FASTQ files
│   └── {sample}/
│       ├── {sample}_R1.fastq.gz
│       └── {sample}_R2.fastq.gz
├── 01_pre_qc/                  # falco reports on merged (pre-fastp) reads
│   └── {sample}/
│       ├── {sample}_R{1,2}_fastqc.html
│       ├── {sample}_R{1,2}_fastqc.zip
│       ├── {sample}_R{1,2}_fastqc_data.txt
│       └── {sample}_R{1,2}_fastqc_summary.txt
├── 02_fastp/                   # fastp-trimmed reads and QC reports
│   ├── {sample}/
│   │   ├── {sample}_R1.fastq.gz
│   │   ├── {sample}_R2.fastq.gz
│   │   ├── {sample}_fastp.html
│   │   └── {sample}_fastp.json
│   ├── {run_name}_fastp_summary.csv      # Compiled per-sample fastp metrics
│   └── {run_name}_general_stats_mqc.yaml # Raw/final read+base counts for MultiQC
├── 03_post_qc/                 # falco reports on fastp-trimmed reads
│   └── {sample}/
│       ├── {sample}_R{1,2}_fastqc.html
│       ├── {sample}_R{1,2}_fastqc.zip
│       ├── {sample}_R{1,2}_fastqc_data.txt
│       └── {sample}_R{1,2}_fastqc_summary.txt
├── 04_seqkit/                  # seqkit stats on fastp-trimmed reads
│   └── {sample}/
│       └── {sample}_seqkit_stats.txt
├── 05_mapping/                 # Only when mapping.enabled: true
│   ├── {sample}/
│   │   ├── {sample}.flagstat                    # samtools flagstat, default format
│   │   ├── {sample}.coverage_summary.txt        # samtools coverage, per contig
│   │   ├── {sample}.sliding_window_coverage.tsv # mean depth per window
│   │   ├── {sample}.sorted.bam                  # kept only when keep_bam: true
│   │   └── {sample}.sorted.bam.bai              # kept only when keep_bam: true
│   └── {run_name}_flagstat_summary.tsv   # Compiled per-sample mapping metrics
├── multiqc_report/
│   ├── {run_name}_multiqc_report.html
│   └── {run_name}_multiqc_report_data/
└── logs/
    ├── sample_manifest.log     # Samples processed, grouped, skipped, and warnings
    ├── lane_merge/
    ├── pre_qc/
    ├── fastp/
    ├── post_qc/
    ├── seqkit/
    ├── fastp_summary/
    ├── bwa_index/              # Only when mapping.enabled: true
    ├── reference_mapping/      # Only when mapping.enabled: true
    ├── reference_coverage/     # Only when mapping.enabled: true
    ├── mapping_summary/        # Only when mapping.enabled: true
    └── multiqc/
```
</details>


---

## Benchmarking
End-to-end, the pipeline ran on 96 low-coverage WGS (genome skims) generated from museum specimens, sequenced across both flowcell lanes (i.e. replicates per lane), in **4 hours and 56 minutes** with the following resources: `lane_merge` 16 GB / 8 threads; `fastqc` 8 GB / 4 threads; `fastp` 16 GB / 8 threads; `seqkit` 8 GB / 4 threads; `multiqc` 16 GB / 2 threads.

This figure is with `mapping.enabled: false`. Reference mapping adds hours per sample and will dominate the total runtime when switched on.

---

## Citations & authorship
This Snakemake pipeline was written by Dan Parsons for the NHMUK Molecular Biology Laboratories/Sequencing Facility.
 
| Tool | URL | Citation | Version |
|---|---|---|---|
| Snakemake | https://snakemake.readthedocs.io/en/stable/ | [Mölder et al., 2025](https://f1000research.com/articles/10-33/v3) | 9.9.0 |
| Falco | https://github.com/smithlabcode/falco | [Brandine & Smith, 2021](https://f1000research.com/articles/8-1874/v2) | 1.2.5 |
| fastp | https://github.com/OpenGene/fastp | [Chen, 2025](https://onlinelibrary.wiley.com/doi/10.1002/imt2.70078) | 1.3.1 |
| MultiQC | https://github.com/MultiQC/MultiQC | [Ewels et al., 2016](https://academic.oup.com/bioinformatics/article/32/19/3047/2196507) | 1.33 |
| seqkit | https://github.com/shenwei356/seqkit | [Shen et al., 2024](https://onlinelibrary.wiley.com/doi/10.1002/imt2.191) | 2.13.0 |
| BWA | https://github.com/lh3/bwa | [Li & Durbin, 2009](https://doi.org/10.1093/bioinformatics/btp324) | 0.7.19 |
| SAMtools | https://github.com/samtools/samtools | [Danecek et al., 2021](https://doi.org/10.1093/gigascience/giab008) | 1.23.1 |
