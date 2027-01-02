# OrthoFinder

OrthoFinder identifies orthologs across species and infers gene and species trees from protein sequences.

OrthoFinder is developed by the [OrthoFinder project](https://orthofinder.github.io/OrthoFinder/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `orthofinder` · `3.2-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/orthofinder/3.2-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/orthofinder) and [GHCR](https://github.com/taffish/orthofinder/pkgs/container/orthofinder).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

OrthoFinder 3.2 defaults to `orthofinder` for orthology inference. Name an individual utility after the launcher or use `orthofinder-utils` to see the available utilities.

- **Transcripts** — `primary_transcript` and `ncbi_primary_transcript` select representative transcripts.
- **Trees and alignments** — `make_ultrametric`, `convert_orthofinder_tree_ids` and `species_tree_alignment` handle tree and alignment files.
- **Orthogroups and orthologs** — `orthogroup_gene_count`, `split_ortholog_files`, `create_hog_fastas` and `mcl_orthogroup_sequences` export counts, tables and sequences.

The stable release has no HTML preview. IQ-TREE 3, RAxML-NG and VeryFastTree are separate. Use new paths without spaces because utilities can overwrite existing files.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install orthofinder 3.2-r2
```

## Quick Start

In a project path without spaces, put one protein FASTA per species in `proteomes/`; `results/` must not exist yet.

```sh
taf-orthofinder-v3.2-r2 -f proteomes -t 8 -a 2 -o results
```

Find the per-species tables in `Orthologs/` inside the new `results/Results_*` directory.

## Usage

### Install and run

Install this release from TAFFISH Hub:

```sh
taf update
taf install orthofinder 3.2-r2
taf-orthofinder --help
taf-orthofinder -- --help
taf-orthofinder -- --version
taf-orthofinder -f proteomes -t 8 -a 2 -o results
```

Provide one protein FASTA file per species. Choose a representative transcript
per gene when appropriate; the wrapper does not make scientific choices for you:

```sh
taf-orthofinder primary_transcript transcripts.fa last_dot
taf-orthofinder orthofinder-utils
taf-orthofinder -f proteomes -A muscle -t 8 -a 2 -o muscle-results
taf-orthofinder -f proteomes -M dendroblast -t 8 -a 2 -o dendro-results
taf-orthofinder --assign extra-proteomes --core core-results/Results_NAME -t 8 -a 2
```

Replace `Results_NAME` with the actual directory. A non-option first argument
selects an in-container executable. Option-leading arguments use `orthofinder`.
Wrapper `--help/--version` describe the TAFFISH package; use `-- --help` and
`-- --version` for upstream. Use a project and analysis-output/core path with no
whitespace. Upstream 3.2 explicitly rejects whitespace in `-o` and in the full
result location used for continuation/assignment; quoting cannot remove this
upstream restriction. Prefer whitespace-free paths for utilities too. Ordinary
shell quotes are not sufficient in the current TAFFISH automatic command mode:
the outer shell removes them before TAFFISH joins the arguments into a command.
For a utility output containing ordinary spaces, preserve literal double quotes
inside single quotes, for example after generating `results/Results_NAME`:

```sh
taf-orthofinder species_tree_alignment results/Results_NAME -o '"species alignment"' --species-names
```

The outer single quotes preserve the inner double quotes for the container
command; those double quotes are not part of the output directory name.
Do not replace this with `-o "species alignment"`, which loses the boundary.
This narrow workaround is for simple utility paths containing spaces, not
arbitrary shell characters (such as quotes, dollar signs or backticks), and it
cannot bypass upstream's analysis-output/core whitespace restriction. Rename
such paths or copy inputs into a whitespace-free project directory instead.

### TAFFISH help

```sh
taf-orthofinder-v3.2-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/orthofinder/3.2-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Version 3.2 output and restart changes

The default now writes compressed per-species `Orthologs/SPECIES.tsv.gz`.
The old `Orthologues/` spelling has changed to `Orthologs/`; downstream code
also needs the new `Single_Copy_Ortholog_Sequences/`,
`Orthogroups/Orthogroups_SingleCopyOrthologs.txt` and
`Comparative_Genomics_Statistics/OrthologsStats_*.tsv` spellings.
Use `-pof` to request pairwise ortholog files during the run, or split selected
results afterwards:

```sh
taf-orthofinder split_ortholog_files results/Results_NAME -o pairwise -t 1
taf-orthofinder species_tree_alignment results/Results_NAME -o alignment --species-names
taf-orthofinder mcl_orthogroup_sequences results/Results_NAME -o mcl-sequences
```

The latter two are new upstream utilities for the concatenated species-tree
alignment and MCL orthogroup FASTAs. They require the complete working files,
not just copied final TSVs. See each utility's `--help`.

A complete result tree includes `Orthogroups/`, `Orthologs/`,
`Species_Tree/`, `Gene_Trees/`, `Resolved_Gene_Trees/`,
`Phylogenetic_Hierarchical_Orthogroups/`,
`Gene_Duplication_Events/`, `Comparative_Genomics_Statistics/`,
`WorkingDirectory/` and `Log.txt`; some outputs depend on the chosen method
and stop point. Technical smoke results are not a scientific accuracy claim.

```sh
taf-orthofinder -f proteomes -og -t 8 -a 2 -o staged-results
taf-orthofinder -fg staged-results/Results_NAME -t 8 -a 2
```

Fresh `-o` must not exist and is only accepted with `-f`, not `--assign`.
Assignment creates a new `Results_*` directory beside the core results directory.
Restart modes can modify the original run in place
and upgrade old directory names: make a backup first. Keep `WorkingDirectory`
and its state/metadata. `split_ortholog_files` skips existing pairwise files
unless `--force` is explicitly supplied; alignment/FASTA utilities can replace
their own outputs, so prefer separate destinations.

## Technical Details

Release: [v3.2-r2](https://github.com/taffish/orthofinder/tree/v3.2-r2) · [Package manifest](https://github.com/taffish/orthofinder/blob/ab15dac716e37e38863c2a17243175311f3b7a23/taffish.toml) · Image: `ghcr.io/taffish/orthofinder:3.2-r2`

<details>
<summary>Package overview</summary>

TAFFISH tool packaging for [OrthoFinder](https://github.com/OrthoFinder/OrthoFinder):
orthogroups, orthologs, gene/species trees and comparative-genomics statistics
from per-species protein FASTA files.

- Package: `orthofinder 3.2-r2`; installed command: `taf-orthofinder`.
- Image: `ghcr.io/taffish/orthofinder:3.2-r2`.
- Declared platforms: `linux/amd64,linux/arm64`.
- Packaging license: Apache-2.0; upstream license files remain unchanged.
- Upstream: official [v3.2](https://github.com/OrthoFinder/OrthoFinder/releases/tag/v3.2),
  commit `c2142b862aea0ea8cfad71a32764572e4b086aa6`.

</details>

<details>
<summary>Runtime and dependency choices</summary>

The existing Python 3.12 Bookworm source-install strategy is retained.
The official sdist is verified against SHA256
`554cc15b4cca86e496c680cccf8697f3b0953ff25403e2ff0d585bd015071adb`.
No OrthoFinder algorithm or release/preview flags are patched.

Included: OrthoFinder and all eleven official console entry points; DIAMOND
2.1.25, FAMSA 2.5.2, MUSCLE 5.3, FastTree 2.1.11, FastME 2.1.6.3,
ASTER/ASTRAL-Pro 1.25.3.8, MCL, BLAST+, MMseqs2, MAFFT and classic RAxML.
The existing small compiler-portability fixes for DIAMOND/MUSCLE remain;
MUSCLE's `-march=native` is removed and its AArch64 macro recognized.
These are dependency build fixes, not OrthoFinder algorithm changes.

Release r2 pins the Python multiarch base by digest and locks complete Debian
package transactions. It uses the regular official Debian repositories with
current signature and expiry checks, and requires every selected package to
match its locked version, architecture, size and SHA256. Repository metadata may
be refreshed; package identities cannot drift. It also locks exact Python
runtime and build inputs by version, filename, size and SHA256. Package versions
preserve the preceding native validation; the build environment is explicit. Python wheel building and final installation run with networking
disabled. Build tooling and downloaded archives remain outside the runtime
image. See [docker/locks/README.md](docker/locks/README.md) for the input identities,
verification rules and readable image receipts.

Unexpected bytes, versions or dependencies fail the build. These locks do not
guarantee server availability or byte-identical compiler output. Keep a built
image digest for exact reuse.

Release r2 vendors the unchanged FastME 2.1.6.3 source archive under
`docker/vendor/` because GitHub-hosted runners could not establish a TCP
connection to its source server. The archive is 1,100,731 bytes and retains
SHA256 `d49ff78cca7b76eadf8443efb33f071a7e8a152618ffa3d8e790f167d0a0b176`.
Its source and license notes are in [docker/vendor/README.md](docker/vendor/README.md).
The build copies this archive into the builder stage and verifies it before
compilation; the original compile commands and FastME version are unchanged.
Normal `taf install` retains this small archive with the app source (plus Git
storage overhead), but the final runtime image does not contain the archive.
The standard container Action is unchanged.

ASTER v1.25 is fetched as the official archive of the same fixed commit
`db2b3e95da5bb0318b933afe1a144eb943ef7cbf`, with SHA256
`f4538195a9d5143774fd6d94dadc73718df4512dba43e2c5b2659e99cdad3b48`.
This replaces an interrupted Git pack transfer; the ASTRAL-Pro source and
compile command are unchanged. The archive is downloaded only during image
construction, not by `taf install`, and is absent from the final image.

IQ-TREE 3, RAxML-NG and VeryFastTree are not included. Custom program configurations
can only use installed executables; `--config FILE` does not install programs.
Full datasets, benchmarks and all alternative scientific methods are not
validated by the tiny packaging checks.

</details>

<details>
<summary>Resources and shared use</summary>

The released CLI does not download reference databases or models.
Proteomes, optional species tree/config files,
and previous `--core` results are project-specific inputs and derived state,
not an independently versioned upstream resource collection. Therefore a
database/model installation helper and automatic resource selection are N/A.
There is no silent reference download fallback.

The official ExampleData, small upstream test proteomes, README, LICENSE and
release configuration are bundled read-only at
`/usr/local/share/doc/orthofinder`. Tests copy them to writable scratch before
running; do not use that image directory as an output location.

An administrator may share project proteomes read-only using normal filesystem
permissions (traversable directories, readable files). Each user supplies a
separate writable output/project directory. Do not concurrently mutate a shared
core run or restart someone else's results. Input-data licensing belongs to the
chosen dataset; the software license does not grant rights to arbitrary inputs.

</details>

<details>
<summary>Backends and GUI boundary</summary>

The wrapper automatically binds the current working directory for all three
backends. Docker uses your UID/GID; Podman additionally uses keep-id; Apptainer
keeps the calling user. Choose a directory writable by that account, without
requiring root or fixing output ownership afterwards. Run from a project
directory containing the inputs and outputs:

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-orthofinder -f proteomes -o results
TAFFISH_CONTAINER_BACKEND=podman taf-orthofinder -f proteomes -o results
TAFFISH_CONTAINER_BACKEND=apptainer taf-orthofinder -f proteomes -o results
```

No GPU, GUI service, listening port or privileged mode is required. Apptainer
requires Linux; macOS users can use Docker or Podman. Site scheduler resources
and CPU/RAM/disk sizing remain the user's responsibility.

GUI discovery checked the release README, extras, entry points and source.
The archive contains HTML viewer code, but `run/cli_options.py` explicitly
sets `PREVIEW_OPTIONS=False`: `--view/--tree-view/--stats-view/--groups-view`
are unreleased development features, omitted from stable CLI help.
`tools/list_tools.py` likewise marks `view_results` as unreleased; it is not a
console entry point. We retain the official code but do not enable or advertise
it as a supported 3.2 GUI. PyQt6 belongs to the upstream docs extra, not the
released CLI. Stable outputs are tables, FASTAs and trees; browser/service
lifecycle checks are N/A for this public surface, not a claimed GUI PASS.

</details>

<details>
<summary>Testing and local development</summary>

```sh
taf check
taf build
./target/taf-orthofinder-v3.2-r2 -- --version
```

Each `orthofinder-smoke MODE` is independent and creates its own writable
temporary directory. Modes cover identity, all helpers, transcript selection,
DIAMOND, aligners, default/dendroblast/MUSCLE pipelines, stop/restart,
assignment and failures. Redirected failures replay bounded stage logs.

The final candidate passed native Linux/amd64 builds and validation with Docker,
Podman and a real read-only Apptainer SIF, plus native ARM64 builds and validation
with Docker and Podman. The 396 exact manifest probes, 110 real-wrapper checks,
101 upstream source-file comparisons on each of five combinations, and five
actual timeout-diagnostic probes passed. Docker and Podman also passed the
manifest probes with a read-only root filesystem as a non-root user; wrapper
checks separately verified host-visible results. Networking was disabled for
the direct probes. Image contents, permissions and locked dependency receipts
were checked for the final candidates.

ARM64 Podman used a task-private Unix-socket connection to the same rootless
engine after the default macOS remote SSH client stalled before container
creation. The client, VM, image, wrapper and application were unchanged; that
client transport issue has not been repaired by this app revision. ARM64
Apptainer was not separately validated. Earlier failed attempts remain in the
maintainer evidence and are not counted as successful validation.

The measured Docker image sizes are 808,828,126 bytes on amd64 and 795,866,802
bytes on ARM64. Source archives, Python build inputs and build caches are absent
from the runtime image. Smoke timeouts now preserve captured partial output and
replay bounded stage diagnostics; successful execution and manifest commands
are unchanged. These packaging checks do not replace production-dataset
scientific validation. This revision is published and indexed.
The local checks do not establish that a public installation was tested.

</details>

## Troubleshooting

- Missing input: run from the directory containing the input folder; missing
  proteomes are an error, not a request to download data.
- Existing output: select a new directory, or deliberately use the appropriate
  restart option with a backed-up complete result tree.
- Old downstream script: update `Orthologues` paths and compressed-table parsing.
- Unknown `--view`: that preview feature is disabled by upstream in stable 3.2.
- Memory/process limits: reduce `-t/-a`; keep enough writable scratch and output
  space. The default analysis-thread count changed in upstream 3.2.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0.

The sdist's top-level LICENSE is GPLv3 and several source headers are GPLv3,
while its pyproject metadata says `LGPL-3.0-only`. These upstream declarations
are inconsistent; this package preserves both rather than relicensing code.
Dependencies retain their own licenses. TAFFISH packaging files are Apache-2.0.
Official examples retain their upstream notices.

Cite the upstream OrthoFinder papers as appropriate:
2015 [Genome Biology](https://doi.org/10.1186/s13059-015-0721-2),
2017 [STRIDE](https://doi.org/10.1093/molbev/msx259),
2019 [Genome Biology](https://doi.org/10.1186/s13059-019-1832-y),
2022 [SHOOT](https://doi.org/10.1186/s13059-022-02652-8), and
2026 [OrthoFinder in Nature Methods](https://doi.org/10.1038/s41592-026-03126-6),
plus [STAG](https://doi.org/10.1101/267914) when applicable.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
