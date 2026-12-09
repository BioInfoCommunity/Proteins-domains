---
layout: default
title: 'The Encyclopedia of Domains (TED)'
---

# The Encyclopedia of Domains (TED)

TED represents the most comprehensive effort so far to identify and classify  structural domains systematically across the entire AFDB ([Andy M. Lau et al., 2024](https://www.science.org/doi/10.1126/science.adq4946)). TED uses a consensus-based strategy that integrates three deep learning-based domain parsing methods to predict domain boundaries in AlphaFold models, and then compares the resulting domains against the CATH structural classification resource for assignment. In its original large-scale analysis, TED identified over 365 million domains across the AFDB, greatly expanding structural domain coverage beyond what was previously accessible from experimentally determined structures or sequence-based approaches alone. The study also identified more than 10,000 previously unseen structural interactions between superfamilies, revealing new examples of domain combinations and broadening our view of protein modularity and evolution across the tree of life. TED website is available at https://ted.cathdb.info/.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/proteins-domains/wp-content/uploads/sites/317/2026/03/Screenshot-2026-03-20-at-12.18.55-1-1024x767.png"
       alt=""
       width="500"
       height="500"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Overview of the TED workflow for large-scale domain classification. Protein structures from the AlphaFold Protein Structure Database are first subjected to AI-based domain segmentation to generate consensus domains (TED). These domains are then assigned to known folds using CATH, while unassigned domains are processed through a novel fold identification pipeline.</figcaption>

A key quality metric associated with  TED is the Q-score. In this context, Qscore is not simply a pairwise structural similarity score; rather, it is a composite measure of assignment quality that incorporates factors such as structural alignment coverage, agreement between parsing methods, domain compactness, mean pLDDT, and an E-value-related term. Together with the level of CATH assignment, this score is used to label TED domain annotations as high-confidence, moderate, or uncertain. TED-derived domain boundaries and classifications have now been integrated into AFDB. When available for a given entry, these annotations can be explored directly through the Domains tab, alongside related information such as residue boundaries, mean pLDDT, CATH assignment level, and Qscore.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/proteins-domains/wp-content/uploads/sites/317/2026/03/Screenshot-2026-03-20-at-12.20.36.png"
       alt=""
       width="500"
       height="500"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Classification of TED domains using the CATH hierarchy. Distribution of TED consensus domains mapped onto the CATH classification scheme.</figcaption>

### **Further resources**

* To explore TED, visit: [TED: The Encyclopedia of Domains](https://ted.cathdb.info/ ).
* To learn how to explore TED annotations in the AlphaFold Database, visit: “[Navigating the AlphaFold Database](https://www.ebi.ac.uk/training/online/courses/navigating-alphafold-database/understanding-the-structure-prediction-page/domains-tab/)“.
* “[Exploring structural diversity across the protein universe with The Encyclopedia of Domains (Science, 2024)](https://www.science.org/doi/10.1126/science.adq4946)“.

## **From domain identification to function prediction**

Once a domain has been identified and classified, whether by sequence or structure, the next step is to use that classification to guide functional inference. This can be highly informative, but it must be interpreted with care.  
The general principle is that if two domains are homologous, they are likely to share some aspects of function, such as a common biochemical role, ligand-binding preference, catalytic mechanism, or conserved active-site architecture. However, the precision of this inference depends strongly on the level of classification and on how closely related the query domain is to experimentally characterised examples. Broad superfamily assignment may support only a general functional hypothesis, whereas more specific family-level classification can allow finer inference.

There is an important complication: structural folds do not uniquely determine function. Some folds, particularly the TIM barrel and the Rossmann-like fold, are exceptionally versatile and are used by proteins with diverse biochemical roles. In such cases, identifying the fold alone is usually insufficient for specific functional prediction. More reliable inference often requires moving to a lower level of classification, such as a CATH FunFam, and examining conserved residues, motifs, ligand-binding features, and other contextual evidence.

By contrast, some more specific domain families show strong functional conservation, so identifying membership in that group may support a much more confident functional assignment. Even then, the predicted function should ideally be treated as a hypothesis to be tested against additional sequence, structural, and experimental evidence.

|  |
| --- |
| **The sampling bias problem** A structurally diverse fold can appear to be functionally narrow if most of its characterised members come from a single organism or pathway; this is however a reflection of where research effort has been directed, not of the fold’s true functional range. Before concluding that ‘all proteins with fold X do function Y’, check how many independent lineages have been experimentally characterised. If characterisation is concentrated in a few model organisms, the observed functional homogeneity may be an artefact of sampling bias rather than an intrinsic property of the fold. |