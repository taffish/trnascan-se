taf-trnascan-se 2.0.13-r1

TAFFISH wrapper for tRNAscan-SE 2.0.13, a command-line package for
detecting and functionally classifying transfer RNA genes in FASTA
sequences.

Usage:
  taf-trnascan-se --help
  taf-trnascan-se --version
  taf-trnascan-se --compile [ARGS...]
  taf-trnascan-se -- [TRNASCAN_ARGS...]
  taf-trnascan-se [TRNASCAN_OPTION_ARGS...]
  taf-trnascan-se tRNAscan-SE [TRNASCAN_ARGS...]
  taf-trnascan-se EukHighConfidenceFilter [ARGS...]
  taf-trnascan-se MitoHighConfidenceFilter [ARGS...]
  taf-trnascan-se cmsearch [ARGS...]

Default command:
  tRNAscan-SE

Common checks:
  taf-trnascan-se -- -h
  taf-trnascan-se tRNAscan-SE -h
  taf-trnascan-se EukHighConfidenceFilter -h
  taf-trnascan-se cmsearch -h

Basic scans:
  taf-trnascan-se -q -Q -o sample.out -f sample.ss -m sample.stats sample.fa
  taf-trnascan-se tRNAscan-SE -B -q -Q -o bacteria.out bacteria.fa
  taf-trnascan-se tRNAscan-SE -A -q -Q -o archaea.out archaea.fa
  taf-trnascan-se tRNAscan-SE -M vert -q -Q -o mito.out mitochondrion.fa

Common output options:
  -o FILE        Final result table
  -f FILE        Secondary structure output
  -s FILE        Isotype-specific score output
  -m FILE        Run statistics
  -b FILE        BED output
  -j FILE        GFF3 output
  -a FILE        Predicted tRNA FASTA output
  -l FILE        Progress log
  -q             Quiet mode
  -Q             Overwrite existing output files
  --thread N     Number of Infernal worker threads

Search modes:
  -E, -B, -A       Eukaryotic, bacterial, or archaeal search mode
  -M mammal|vert   Mitochondrial tRNA search mode
  -O, -G           Other organellar or general tRNA model
  -I               Infernal-based search mode
  -L               Legacy tRNAscan, EufindtRNA, and COVE mode
  --mid, --max     Infernal sensitivity modes; --max is slower

High-confidence filter:
  taf-trnascan-se tRNAscan-SE --detail -H -q -Q -o sample.out -f sample.ss sample.fa
  taf-trnascan-se EukHighConfidenceFilter -i sample.out -s sample.ss -o high-confidence -p sample

Packaged commands:
  tRNAscan-SE, EukHighConfidenceFilter, MitoHighConfidenceFilter, fasta2gsi,
  sstofa, eufindtRNA, trnascan-1.4, covels-SE, coves-SE, cmsearch, cmscan,
  cmalign, and other Infernal helper commands.

Notes:
  tRNAscan-SE does not provide a separate --version command. Use
  taf-trnascan-se -- -h or taf-trnascan-se tRNAscan-SE -h to see the upstream
  runtime banner, which reports tRNAscan-SE 2.0.13 (Jul 2026).

  Use -Q in noninteractive batch jobs when output files may already exist.
  Use --thread N to avoid letting Infernal use all available CPUs.

  High-confidence filters require detailed tRNAscan-SE 2.0 output generated
  with --detail -H.

  Models, genetic-code tables, configuration, and upstream demo inputs are
  installed under /opt/trnascan-se inside the container.

Command mode:
  The first non-option argument is treated as an executable in the container.
  Prefer taf-trnascan-se tRNAscan-SE ... for explicit upstream calls and
  taf-trnascan-se EukHighConfidenceFilter ... for helper scripts. Use
  taf-trnascan-se -- -h for option-leading arguments to the default command.

Platform:
  Native container builds are intended for linux/amd64 and linux/arm64.
  tRNAscan-SE and Infernal 1.1.5 are compiled from source for each
  architecture.

Boundaries:
  Reference genomes, GtRNAdb data, web-service functionality, downstream
  annotation pipelines, and alternative tRNA callers are not bundled. Smoke
  tests use only upstream demo data and do not prove scientific correctness
  for every organism, model, or output mode.

Upstream:
  Source: https://github.com/UCSC-LoweLab/tRNAscan-SE
  Website: https://trna.ucsc.edu/tRNAscan-SE/
  Version: 2.0.13
  License: GPL-3.0-or-later
  Citation: Chan et al. 2021, DOI 10.1093/nar/gkab688, PMID 34417604
