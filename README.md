# Single cell analyses on neuroblastoma-specific CD8⁺ T cells of isotype control vs anti-CD40 treatment

This repository contains the codes used in the XX publication "CD40 agonism redirects the exhaustion trajectory of neuroblastoma-specific CD8⁺ T cells beginning in the tumor-draining lymph node". Tumor-bearing mice reconstituted with OT-I CD45.1⁺ CD8⁺ T cells received agonistic anti-CD40 (n = 12 mice) or isotype control (n = 12 mice). On day 35, tumor-infiltrating lymphocytes (TIL) and cells from tumor-draining lymph nodes (dLN) were collected from all 24 mice. 

The analyses come from cell hashing (HTO) of pooled tissues (dLN or TIL) that use oligonucleotide-conjugated antibodies (ADT) alongside single-cell RNA-seq gene expression (GEX) using 10x Genomics Chromium Single Cell 5′ v2 platform.

GEX: Single-cell 5′ gene expression library from sorted OT-I CD8⁺ T cells pooled from tumors [or draining lymph nodes] of 9464D-OVA-bearing mice treated with anti-CD40 or isotype control (n = 12 mice/group); cells from each mouse labeled with a unique hashtag.

ADT + HTO: Cell hashing (Antibody Capture) library from the same cell pool as the matched GEX library; each of 24 mice labeled with a unique TotalSeq-C hashtag to assign cells to mouse and treatment group and containing 30-marker TotalSeq-C surface protein panel (CITE-seq).

## Abstract:

The role of CD8+ T cells in antitumor immunity to neuroblastoma is unclear. CD8+ T cell density correlates with survival but what limits their control of the tumor is incompletely defined. CD8+ T cell depletion accelerated growth of the syngeneic 9464D murine neuroblastoma and shortened survival. Intratumoral CD8+ T cells acquired a terminal exhaustion phenotype as tumors progressed. The TCF-1+ stem-like fraction contracted before that phenotype peaked. Expression of a model neoantigen generated antigen-specific responses that slowed outgrowth, yet tumors formed in every animal. Blocking PD-1 to functionally enhance these exhausted cells produced only modest protection to tumors. Thus, neoantigen availability is not the only barrier in this model. We therefore targeted priming with agonistic anti-CD40 and expanded neuroblastoma-specific CD8⁺ T cells in the draining lymph node. The TCF-1+ fraction fell there and rose within the tumor. Trajectory analysis resolved a differentiation arc from a stem-like state in the lymph node to exhausted states in the tumor. Anti-CD40 shifted cells along this trajectory toward activated and proliferative states. Tumor control improved without more intratumoral antigen-specific CD8+ T cells and extended to parental tumors. We identify the tumor-draining lymph node as a principal site where CD40 agonism redirects neuroblastoma-specific CD8+ T cell differentiation.

## Link to the paper:

Mingkee Achom*, Grace M. Zelis*, Elinor L. DeCleene*, Naomei E. Lidman, Jocelyn R. Andrews, Rebeca J. Rodriguez, Amy G. Reynolds, Daniela Vega-Mendoza, Yu Sun, Jose Almeida Santos, Kelly P. Burke, Mohammad Muhtaher, Satyaki Sengupta, Natalie B. Collins, Francesca Alvarez Calderon, Ulrike Gerdemann, Rani E. George, Allison F. O’Neill, Nir Hacohen, Arlene H. Sharpe, Marc A. Schwartz**, Jared H. Rowe** bioRxiv


## Link to the GEO data submission:

## The repository has been divided into-

1. sc-RNAseq analyses with Scanpy- from preprocessing, quality control to clustering
2. Differential expression analyses and gene set scoring on neuroblastoma-specific CD8 T-cells
3. Pseudobulk enrichment analyses
4. PAGA graph abstraction and pseudo-time inference
5. Cell fate probabilities analyses using Palantir
