# HcgG Boltz-2 input files

Boltz-2 input file(s) used to predict the structure of HcgG, accompanying the manuscript.

## Contents

- `20260319_HcgG_SAM_Zn_SF4.yaml` — Boltz-2 input: HcgG protein chain with
  bound ligands (SF4 [4Fe-4S] cluster, SAM, and Zn) and the bond constraints
  defining the [4Fe-4S]/SAM and Zn coordination sites.

## Reproducing

Run with [Boltz](https://github.com/jwohlwend/boltz):

```bash
boltz predict 20260319_HcgG_SAM_Zn_SF4.yaml --use_msa_server
```
