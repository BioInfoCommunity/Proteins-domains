---
layout: default
title: 'SCOP/SCOPe – Structural Classification of Proteins'
---

# SCOP/SCOPe – Structural Classification of Proteins

SCOP (and its successor SCOP2 , and  maintained extension SCOPe), are major structural domain classification databases alongside CATH ([Murzin, A. G., *et al.,* 1995](https://compbio.berkeley.edu/people/brenner/pubs/murzin-1995-jmb-scop.pdf?utm_source=chatgpt.com), [Fox, N. K., et al., 2014](https://academic.oup.com/nar/article/42/D1/D304/1058076?utm_source=chatgpt.com), [Andreeva, A., *et al.,* 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7139981/?utm_source=chatgpt.com)) Historically, SCOP placed particularly strong emphasis on expert manual curation: classifications were made by experienced structural biologists exercising scientific judgement, rather than relying primarily on automated algorithms.

SCOP uses a similar hierarchical framework to CATH, with four primary levels:

* **Class**: Based on secondary structure content. SCOP defines four classes: all-α, all-β, α/β (interspersed), and α+β (segregated), with a fifth class for small disulfide-rich proteins and a sixth for multi-domain proteins and peptides. This is the same broad framework as Section 1. SCOP and CATH differ somewhat in how mixed α/β architectures and multi-domain proteins are represented.
* **Fold**: Groups domains with the same major secondary structures in the same arrangement and with the same topological connections, the equivalent of CATH’s Topology level. Two domains assigned to the same fold may or may not share a common evolutionary ancestor; fold similarity can arise by convergent evolution (arriving at the same structural solution independently).
* **Superfamily**: Groups domains with a probable common evolutionary ancestor, based on structural, functional, and sometimes sequence evidence. This is a stronger claim than fold identity alone.
* **Family**: Groups domains with clear, unambiguous evolutionary relationships, typically defined by high sequence identity or highly similar structure and function.

SCOP2, the most recent version of the database, extends this framework to accommodate proteins that don’t fit the classical hierarchical model, including proteins with unusual evolutionary relationships and fold changes, multi-domain proteins and proteins with discontinuous domains representing close family and distant superfamily fingerprints, and introduces a more network-like representation of relationships rather than a strict hierarchical tree.

CATH vs. SCOP: similar but not identical

Both CATH and SCOP classify protein structural domains hierarchically, from broad structural classes to more specific evolutionary groupings. Although their hierarchies are conceptually similar, they are not identical, and differences in classification are common, particularly at the fold/topology and superfamily levels. These discrepancies arise from several factors, including differences in domain boundary definitions, the absence of strict quantitative criteria for defining folds, and the balance between automated methods and expert curation used by each resource. As a result, domains grouped within a single topology in CATH may be divided across multiple folds in SCOP, or vice versa. Importantly, such differences do not necessarily reflect errors but rather the philosophical underpinnings of each individual database and inherent challenges of describing protein structure space, where boundaries can be ambiguous and classifications may depend on subjective or context-dependent decisions.

When the two databases disagree, examining both assignments can provide useful insight into uncertainties in domain definition, structural similarity, or evolutionary relationships.