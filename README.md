# txt2icd

An early, unfinished experiment (October 2020) toward coding free text to clinical
classifications. Despite the name, the code never reaches ICD.

## What it does

- Reads UMLS Metathesaurus release files (`MRCONSO`, `MRHIER`, `MRREL`, `MRSAT`), using
  `MRFILES.RRF` and `MRCOLS.RRF` to get each file's column names and types
  (`R/get_umls_fields.R`, `R/get_umls_field_types.R`, `R/read_umls_file.R`).
- Keeps only the MeSH source vocabulary (`SAB = MSH`).
- Reads two tab-separated files of text chunks already tagged with UMLS concept IDs
  (`data/phess_cat.txt`, `data/vdi_cat.txt`), takes the top concept per chunk, and places
  those concepts in the MeSH hierarchy as a tree (`data.tree`).

`explore/extractUMLS.R` is scratch work exploring the UMLS file layout.

## Data

No data is included (`data/` is gitignored). The UMLS Metathesaurus needs a UMLS licence
from the US National Library of Medicine; it is expected unpacked under `data/META/`.
The two concept-tagged text files came from a separate concept-extraction step that is
not in this repo.

## Stack and how to run

R, using {drake} (`R/plan.R`, `_drake.R`). The workflowr site has only placeholder pages.

    Rscript -e 'drake::r_make()'

## Status

Unfinished; unmaintained, archived 2026-12.
