# taf-trnascan-se

TAFFISH wrapper for [tRNAscan-SE](https://github.com/UCSC-LoweLab/tRNAscan-SE),
the transfer RNA gene detection and functional classification package from the
Lowe Lab. tRNAscan-SE 2.0 uses Infernal covariance-model searches by default
and also preserves legacy tRNAscan/EufindtRNA/COVE modes for compatibility.

## Package Identity

| Field | Value |
| --- | --- |
| name | `trnascan-se` |
| command | `taf-trnascan-se` |
| version | `2.0.13-r1` |
| kind | `tool` |
| container | `ghcr.io/taffish/trnascan-se:2.0.13-r1` |
| upstream | tRNAscan-SE `v2.0.13` |
| runtime version | `tRNAscan-SE 2.0.13 (Jul 2026)` from `tRNAscan-SE -h` |

## What This App Provides

This app builds tRNAscan-SE `2.0.13` from the official GitHub tag tarball,
pinned by SHA256. The image includes:

- `tRNAscan-SE` as the default upstream command;
- tRNAscan-SE model, genetic-code, configuration, demo, and Perl library files;
- upstream helper scripts `EukHighConfidenceFilter`,
  `MitoHighConfidenceFilter`, `fasta2gsi`, and `sstofa`;
- upstream-compiled legacy helper programs `eufindtRNA`, `trnascan-1.4`,
  `covels-SE`, and `coves-SE`;
- Infernal `1.1.5` built from its official source tarball, including
  `cmsearch`, `cmscan`, and `cmalign`, made available in the tRNAscan-SE
  install directory expected by the upstream configuration;
- runtime utilities used by upstream scripts, including Perl, `hostname`, and
  `ps`.

Upstream `v2.0.13` is a focused maintenance release for GCC 15 compilation in
legacy modes (`-L`, `-t`, and `-e`). The packaged command surface is otherwise
the same as the existing 2.0 local command-line distribution.

## Usage

Show TAFFISH wrapper help:

```sh
taf-trnascan-se --help
```

Show upstream tRNAscan-SE help and version banner:

```sh
taf-trnascan-se -- -h
taf-trnascan-se tRNAscan-SE -h
```

Scan a FASTA file with the default eukaryotic Infernal-based mode:

```sh
taf-trnascan-se -q -Q -o sample.out -f sample.ss -m sample.stats sample.fa
```

Use explicit command mode for readability:

```sh
taf-trnascan-se tRNAscan-SE -B -q -Q -o bacteria.out bacteria.fa
```

Write common output formats:

```sh
taf-trnascan-se tRNAscan-SE \
  -q \
  -Q \
  --thread 8 \
  -o sample.out \
  -f sample.ss \
  -s sample.iso \
  -m sample.stats \
  -b sample.bed \
  -j sample.gff \
  -a sample.fa \
  genome.fa
```

Run mitochondrial or archaeal searches:

```sh
taf-trnascan-se tRNAscan-SE -M vert -q -Q -o mito.out mitochondrion.fa
taf-trnascan-se tRNAscan-SE -A -q -Q -o archaea.out archaeal_genome.fa
```

Run the eukaryotic high-confidence filter on detailed tRNAscan-SE 2.0 output:

```sh
taf-trnascan-se tRNAscan-SE --detail -H -q -Q -o sample.out -f sample.ss sample.fa

taf-trnascan-se EukHighConfidenceFilter \
  -i sample.out \
  -s sample.ss \
  -o high-confidence \
  -p sample
```

Use legacy compatibility mode:

```sh
taf-trnascan-se tRNAscan-SE -L -q -Q -o legacy.out genome.fa
```

## Outputs And Runtime Notes

The primary result table is controlled by `-o/--output`. Secondary structure,
isotype-specific scores, statistics, BED, GFF3, predicted tRNA FASTA, progress
log, first-pass candidates, false positives, and missed sequence reports are
available through upstream options such as `-f`, `-s`, `-m`, `-b`, `-j`, `-a`,
`-l`, `-r`, `-F`, and `--missed`.

Use `-Q/--forceow` in batch workflows when rerunning into existing output
paths. Use `--thread N` to limit Infernal worker threads; without it,
tRNAscan-SE asks Infernal to use available threads.

The high-confidence filter scripts expect tRNAscan-SE 2.0 result tables with
isotype-specific model columns and score breakdown columns, so generate their
`-i/--result` input with `--detail -H`.

The installed upstream configuration lives at
`/opt/trnascan-se/bin/tRNAscan-SE.conf`. Models and genetic-code tables live
under `/opt/trnascan-se/lib/tRNAscan-SE`, and the upstream demo files are under
`/opt/trnascan-se/share/doc/tRNAscan-SE/Demo`.

## Command Mode

This is a normal TAFFISH tool app with command mode enabled. The wrapper is
intentionally thin:

```taf
<taf-app:container:ghcr.io/taffish/trnascan-se:2.0.13-r1>
tRNAscan-SE ::*ARGV*::
```

Because command mode treats a first non-option argument as an executable inside
the container, use `taf-trnascan-se tRNAscan-SE ...` for explicit upstream
calls and `taf-trnascan-se EukHighConfidenceFilter ...` or
`taf-trnascan-se cmsearch ...` for packaged helpers. The form
`taf-trnascan-se -- -h` is mainly for passing option-leading arguments to the
default `tRNAscan-SE` command.

## Platform Notes

The image is intended for native `linux/amd64` and `linux/arm64` builds.
tRNAscan-SE and Infernal are both built from source for each target
architecture.

## Boundaries

This app does not bundle reference genomes, precomputed annotation databases,
GtRNAdb data, web-service functionality, downstream genome annotation
pipelines, or alternative tRNA callers such as ARAGORN. It packages the
standalone upstream command-line distribution, its local models, Infernal, and
the helper tools needed by tRNAscan-SE's documented local modes.

The smoke tests use the upstream demo FASTA and small synthetic runs to verify
container wiring, version binding, Infernal integration, output formats,
high-confidence filtering, and legacy helper availability. They do not validate
large-genome performance, every search-mode combination, or scientific accuracy
on production genomes.

## Smoke Coverage

The app smoke metadata checks:

- `tRNAscan-SE`, high-confidence filters, conversion scripts, legacy helper
  binaries, Infernal commands, Perl, `hostname`, and `ps` exist;
- `tRNAscan-SE -h` reports `tRNAscan-SE 2.0.13`;
- Infernal commands report `INFERNAL 1.1.5`;
- high-confidence filter help text is reachable;
- the upstream demo FASTA produces result, secondary structure,
  isotype-specific, statistics, BED, GFF3, and predicted FASTA outputs;
- the eukaryotic high-confidence filter processes tRNAscan-SE output;
- legacy `-L` mode runs on the upstream demo input.

## Upstream

- Source: <https://github.com/UCSC-LoweLab/tRNAscan-SE>
- Website: <https://trna.ucsc.edu/tRNAscan-SE/>
- Release: <https://github.com/UCSC-LoweLab/tRNAscan-SE/releases/tag/v2.0.13>
- License: GPL-3.0-or-later, with bundled historical trnascan and COVE license
  notices preserved in the upstream `LICENSE` and `COPYING` files
- Citation: Chan et al. 2021, "tRNAscan-SE 2.0: improved detection and
  functional classification of transfer RNA genes", DOI
  `10.1093/nar/gkab688`, PMID `34417604`
