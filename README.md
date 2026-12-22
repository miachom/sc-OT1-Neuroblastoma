# Single cell analyses on neuroblastoma-specific CD8⁺ T cells of isotype control vs anti-CD40 treatment


This repository contains the codes used in the XX publication "CD40 agonism redirects the exhaustion trajectory of neuroblastoma-specific CD8⁺ T cells beginning in the tumor-draining lymph node". Tumor-bearing mice reconstituted with OT-I CD45.1⁺ CD8⁺ T cells received agonistic anti-CD40 (n = 12 mice) or isotype control (n = 12 mice). On day 35, tumor-infiltrating lymphocytes (TIL) and cells from tumor-draining lymph nodes (dLN) were collected from all 24 mice. 

The analyses come from cell hashing (HTO) of pooled tissues (dLN or TIL) that use oligonucleotide-conjugated antibodies (ADT) alongside single-cell RNA-seq gene expression (GEX) using 10x Genomics Chromium Single Cell 5′ v2 platform.

GEX: Single-cell 5′ gene expression library from sorted OT-I CD8⁺ T cells pooled from tumors [or draining lymph nodes] of 9464D-OVA-bearing mice treated with anti-CD40 or isotype control (n = 12 mice/group); cells from each mouse labeled with a unique hashtag.

ADT + HTO: Cell hashing (Antibody Capture) library from the same cell pool as the matched GEX library; each of 24 mice labeled with a unique TotalSeq-C hashtag to assign cells to mouse and treatment group and containing 30-marker TotalSeq-C surface protein panel (CITE-seq).

## Link to the paper:

## Link to the GEO data submission:

## The repository has been divided into-

1. sc-RNAseq analyses with Scanpy- from preprocessing, quality control to clustering
2. Differential expression analyses and gene set scoring on neuroblastoma-specific CD8 T-cells
3. Pseudobulk enrichment analyses
4. PAGA graph abstraction and pseudo-time inference
5. Cell fate probabilities analyses using Palantir
