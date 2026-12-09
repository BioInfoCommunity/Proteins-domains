---
layout: default
title: 'AlphaFold and the transformation of domain identification'
---

# AlphaFold and the transformation of domain identification

All of the methods and databases described above share one foundational constraint: they were built in an era of structural scarcity. For many years the number of known protein sequences greatly exceeded the number of experimentally determined structures, which restricted structure-based classification and domain identification to the subset of sequence space represented in the Protein Data Bank (PDB).

AlphaFold 2, developed by DeepMind, marked a major advance in protein structure prediction by achieving accuracy competitive with experiment in many cases. Following this, the AlphaFold Protein Structure Database (AFDB), developed in collaboration with EMBL-EBI, made predicted structures available at an unprecedented scale and now contains over 240 million models.

For domain identification and classification, the implications are substantial. Structure-based domain identification methods ([Wang Y. et al., 2021](https://doi.org/10.1016/j.csbj.2021.01.041)) , previously constrained by the experimentally solved structures in the PDB, can now be applied at proteome-wide scale. This greatly expands the possibility of detecting remote evolutionary relationships that may be invisible at the sequence level alone.

In practice, domain boundaries can often be analysed using the Predicted Aligned Error (PAE) plot. Regions forming square blocks of low PAE along the diagonal typically indicate parts of the model whose internal relative positions are predicted with high confidence, which is often consistent with individual domains. By contrast, high PAE between such blocks suggests uncertainty in the relative positioning of those regions, as may occur for flexible linkers or domains with variable orientations. Because PAE reflects confidence in relative placement rather than domain definition itself, it should be interpreted alongside the structure and per-residue confidence scores such as pLDDT.

**Below is the AlphaFold prediction plot for the [cDNA FLJ57038](https://alphafold.ebi.ac.uk/entry/AF-B4E2F9-F1?activeTab=domains) protein. Click the ‘i’ icons below to learn more about the domains tab**.

|  |
| --- |
| **Further resources** |
| – To learn more about AlphaFold, see the EMBL-EBI course “[AlphaFold: A practical guide](https://www.ebi.ac.uk/training/online/courses/alphafold/)” – To learn more about how to navigate the Alphafold Database, check the course “[Navigating the AlphaFold Database](https://www.ebi.ac.uk/training/online/courses/navigating-alphafold-database/)”. |