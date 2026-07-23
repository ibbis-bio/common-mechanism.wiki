This page guides you through the transition from `commec` v1.x to **version 2.0**. If you have been using v1, this is the quickest way to orient yourself to what has changed. For the full current documentation, see [Install](Install), [Tutorial](Tutorial), and [Command Line Usage](Command-Line-Usage). The v1.0 documentation remains available in the [v1.0 Documentation Archive](v1.0-Documentation-Archive).

## Highlights

- **Regional control lists** are the flagship v2.0 feature — screening results can now be interpreted against specific national/regional control lists, and a new [`commec list`](Command-Line-Usage#list) command lets you inspect them.
- **DIAMOND has been removed** — protein search now always uses BLASTX.
- **`commec split` has been removed** — screen multi-record FASTA files directly.
- **Databases are smaller and easier to install** (~7 GB download, ~38 GB on disk) via a reworked `commec setup`, and the NCBI taxonomy database is no longer required.
- **The HTML report has been completely rebuilt** as a self-contained, offline file.
- **Config YAML is validated more strictly.**

## New: regional control lists and dynamic annotations

The taxonomy search can now flag or warn per **control list**, with **regional context**. Control lists shipped with the databases include the Australia Group Common Control List and national export controls (e.g. Brazil, China, EU, India, Russia).

- Add jurisdiction context to a screen with the new `--regions` flag, which takes a **comma-separated** list of two-letter codes:
  ```bash
  commec screen -y config.yaml --regions BR ./input.fasta
  ```
  The same regions can be set in your config under `control_lists.regions` (default: `all`).
- Inspect the available lists with the new `commec list` command:
  ```bash
  # Summarise all imported control lists
  commec list -l -y config.yaml
  ```
  > Note: `commec list`'s own `--regions` takes a **space-separated** list (e.g. `-r NZ US`), which differs from `screen`'s comma-separated form.

## Removed commands and options

### `commec split` (removed)
The `split` helper (which broke a multi-record FASTA into one file per record) has been removed. In v2.0 you can screen a multi-record FASTA directly — each record is screened independently.

### DIAMOND (removed)
Protein search now always uses **BLASTX**; DIAMOND is no longer supported.
- The CLI flags `-p/--protein-search-tool` and `-j/--diamond-jobs` remain only as **deprecated no-ops** (they have no effect and will emit a deprecation notice).
- The YAML keys `protein_search_tool` and `diamond_jobs` are accepted but ignored with a warning.
- You no longer need a DIAMOND-formatted (`.dmnd`) protein database.

## Databases: re-download and re-point

The database layout and hosting changed, so **you must re-install your databases** with `commec setup`.

- `commec setup` now **requires** a target: either `-d <dir>` or `-y <config.yaml>` (running it with no arguments no longer works).
  ```bash
  commec setup -d ~/commec-dbs/
  ```
  This downloads and extracts the databases and writes a ready-to-use `config.yaml` into that directory.
- New `setup` options: `-m/--mock` (dry run — show what would be downloaded/updated), `-e/--experimental` (fetch experimental databases), and `-r/--restore <output.json>` (reproduce the exact database revisions used for a previous run).
- Databases are hosted at `databases.commec.io`, downloaded as checksum-verified `.tar.zst` archives (requires `tar` and `zstd`, both included in the conda environment).
- **New directory layout:**
  ```
  [databases_path]/
  ├── biorisk/
  ├── best_match/
  │   ├── protein/
  │   └── nucleotide/
  ├── low_concern/
  │   ├── dna/
  │   ├── rna/
  │   └── protein/
  └── control_lists/
  ```
- The **NCBI taxonomy database is no longer required** (regional control-list annotations replace it), and there are no longer separate `nr_blast` / `nt_blast` / `nr_dmnd` directories or manual NCBI downloads.
- Optionally set `auto_update_databases: true` in your config to have `commec screen` check for database updates.

## Stricter config YAML

Configuration files are now validated more strictly (this catches silent mistakes, but may reject v1 configs):

- **`base_paths.default` is required** — set it via `-d`, in the YAML (`base_paths: {default: /abs/path}`), or by running `commec setup`. There is no longer a relative `commec-dbs/` default.
- **All paths in the YAML must be absolute.** (The command-line `-d` may still be relative.)
- **Unknown or misspelled keys are now rejected with an error** (previously only a warning). The deprecated DIAMOND keys are the only exception (warn-and-ignore).
- A `--config` path that does not exist now raises an error rather than silently falling back to packaged defaults.

## Output changes

- **`<prefix>_summary.html`** has been completely rebuilt: it is now fully **self-contained and offline** (no Plotly/JS framework or external assets), with Flag / Warning / Clear / Skipped status tabs, per-sequence severity maps, best-match cards that link out to UniProt and NCBI, and a control-list drill-down with country chips.
- **`<prefix>.output.json`** has been restructured: a `database_info` block (search-tool versions and database revisions) is included, alongside `commec_info.json_output_version`; each query's `status` reports `biorisk`, `protein_taxonomy`, `nucleotide_taxonomy`, `low_concern`, and a `rationale`.
- **Intermediate output files** now use `low_concern` naming (e.g. `*.low_concern.hmmscan`, `*.low_concern.cmscan`, `*.low_concern.blastn`), and each run's outputs are organised into `input_<name>/` and `output_<name>/` subdirectories.
- **`commec flag`** gains `-e/--evalportal-format` for output compatible with the IBBIS screening evaluation portal.

## Migration checklist

1. Update the package (e.g. `conda update commec`).
2. Re-download databases with `commec setup -d <dir>` (the old layout will not work).
3. Regenerate or update your `config.yaml` — use the one `commec setup` writes, and make sure every path is absolute and `base_paths.default` is set.
4. Remove any `commec split` steps; screen multi-record FASTAs directly.
5. Remove any `-p/--protein-search-tool` / `-j/--diamond-jobs` flags and `protein_search_tool` / `diamond_jobs` YAML keys.
6. (Optional) Add `--regions` / `control_lists.regions` to interpret results against specific jurisdictions, and explore `commec list`.
