# earful

earful files each feedback item under every taxonomy theme whose phrases appear in it as whole words, counts the items per theme, and quotes cited examples word for word from the source items, so the verify command can re-derive every count and citation from the same folder.

Earful reads a folder of feedback and produces theme counts where every theme carries verbatim cited examples from the source items. A rerun on the same folder with the same taxonomy reproduces the output byte for byte. It is a local tool with no hosted service, no dashboard, and no network calls in its counting path.

## Run it

From a clone, count the eleven synthetic items in the getting started example and verify the result. The repo pins Rust 1.91 in rust-toolchain.toml, and rustup installs that toolchain on first use if it is missing.

```sh
git clone https://github.com/david-engelmann/earful.git
cd earful
cargo run -q -p earful-cli -- count --folder examples/getting-started/corpus --taxonomy examples/getting-started/taxonomy.json --out /tmp/earful-run
cargo run -q -p earful-cli -- verify --folder examples/getting-started/corpus --taxonomy examples/getting-started/taxonomy.json --themes /tmp/earful-run/themes.json
```

```text
items=11 untagged=1 exact_duplicates=0 near_duplicate_pairs=0 themes=3 suppressed=1
  crashes: 3
  praise: 3
  wishlist: 3
ALL CHECKS PASS
```

The count writes themes.json and themes.md into /tmp/earful-run. The battery theme matches one item, under the minimum support of three, so it is listed as suppressed rather than dropped. The readable summary opens like this.

```text
# Feedback themes

Items analysed 11. Items with no theme 1. Exact duplicates excluded 0. Near duplicate pairs flagged 0.

## Crashes and freezes (3 items, 27.3%)

- [item-01] "The app crashes every time I open the settings page."
- [item-02] "It crashes on launch since the last update and freezes on the home screen."
- [item-08] "It freezes when I attach a photo."
```

## Scope and boundaries

| earful does | earful does not |
|---|---|
| Count the themes a taxonomy file names, with item ids and verbatim citations | Discover new themes on its own |
| Report how many items matched no theme | Hide the untagged share or file every item somewhere |
| Reproduce the same output byte for byte on a rerun with the same folder and taxonomy | Call a model or the network in its counting path |
| Read a folder of .txt or .md files, a CSV file, or a JSONL file | Read mail archives, PDF files, or live connectors in version 1 |
| Count labels a person or a model produced once and froze into a labelling file | Re-label items on each run |
| Run locally from the command line | Host a service or a dashboard |

## Docs

- [docs/README.md](docs/README.md) maps the design records, the evidence, and the build slices.
- [docs/TAXONOMY.md](docs/TAXONOMY.md) covers writing a taxonomy, how matching works, and minimum support.
- [docs/FORMATS.md](docs/FORMATS.md) is the reference for every file the tool reads and writes.
- [examples/](examples/README.md) has three worked examples, the getting started count, the labelling path, and the export path.

## What it does

You point earful at a folder of app reviews, support mail saved as text, survey free text, or issue exports. It counts how many items support each theme in a taxonomy file you own and can edit. How to write that file is covered in docs/TAXONOMY.md. For every theme it prints the count, the share of analysed items, the item ids, and up to five quoted examples taken word for word from the source items. A verify command re-derives every count from the folder and fails if any quoted example is not found verbatim in its source item.

Earful does theme accounting, not theme discovery. It counts the themes its taxonomy names and reports plainly how many items matched no theme at all. Labels produced once by a person or a model can be frozen into a labelling file and counted from then on as data, so the counting itself never depends on a model call. The labelling path is worked end to end in examples/labelling.

## How it is used

Version 1 reads three input shapes. A folder of .txt or .md files with one feedback item per file. A CSV file with a required column named text and optional columns named id, source, date, and rating. A JSONL file with a required field named text and the same optional fields. Other shapes, including mail archives, PDF files, and live connectors, are refused in version 1 and can be converted into one of the supported shapes first.

A run produces two files. The file themes.json is the machine readable record with the taxonomy version and hash, the corpus hash, per theme counts and item ids, and the citations. The file themes.md is the same result as a readable summary. Both formats, and the labelling and audit files, are specified in docs/FORMATS.md.

A stricter export shape is checked by the check-export command, which validates ids, sources, dates, and ordering against the export contract in docs/DUSKFM-EXPORT.md before anything is counted. The import command runs that check, counts the export, verifies its own output, and reconciles the export line count against the counted items before it reports success. The export path is worked end to end in examples/import.

A worked example with eleven synthetic items and a four theme taxonomy lives in examples/getting-started, with the commands to run it and the exact numbers to expect.

## Current state

The counting core, all three input shapes, the verify command, and the audit command are implemented in Rust with the core crate on the standard library only. The command line carries count, verify, audit, score, propose, audit-labels, freeze, check-export, and import. The design was tested before the repository was created by running a small prototype of the counting core over 600 real app reviews, and the shipped taxonomy 0.2 was measured on that same corpus under the precision gate described in docs/AUDIT.md. Every counted theme in taxonomy 0.2 scored precision 1.00 on its sampled citations after two themes were redesigned and two were pulled for sitting under the measurement floor. The full record is in docs/AUDIT-RECORD-0.2.md, with the design in docs/DESIGN.md and the v1 input fence in docs/AMENDMENT.md. A later rerun with the Rust binary reproduced the taxonomy 0.2 counts exactly and byte for byte, and the proof stands in docs/RERUN-PROOF-0.2.md. Hardening since then covers citations that end mid abbreviation, near duplicate detection at export scale, a nesting limit in the JSON parser, byte order marks in exports written by other tools, verification of the Markdown rendering as well as the JSON record, and a determinism stress test in the suite. What remains is the first run against a real dusk.fm export, which is specified in docs/DUSKFM-EXPORT.md. The documents folder carries an index at docs/README.md mapping the design records, the evidence, and the build slices.

## License

Licensed under either of Apache License, Version 2.0 or MIT license at your option.
