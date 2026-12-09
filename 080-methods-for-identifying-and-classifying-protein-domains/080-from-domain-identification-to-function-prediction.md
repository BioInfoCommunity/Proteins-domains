---
layout: default
title: 'From domain identification to function prediction'
---

# From domain identification to function prediction

Once a domain has been identified and classified, whether by sequence or structure, the next step is to use that classification to guide functional inference. This can be highly informative, but it must be interpreted with care.

The general principle is that if two domains are homologous, they are likely to share some aspects of function, such as a common biochemical role, ligand-binding preference, catalytic mechanism, or conserved active-site architecture. However, the precision of this inference depends strongly on the level of classification and on how closely related the query domain is to experimentally characterised examples. Broad superfamily assignment may support only a general functional hypothesis, whereas more specific family-level classification can allow finer inference.

There is an important complication: structural folds do not uniquely determine function. Some folds, particularly the TIM barrel and the Rossmann-like fold, are exceptionally versatile and are used by proteins with diverse biochemical roles. In such cases, identifying the fold alone is usually insufficient for specific functional prediction. More reliable inference often requires moving to a lower level of classification, such as a CATH FunFam, and examining conserved residues, motifs, ligand-binding features, and other contextual evidence.

By contrast, some more specific domain families show strong functional conservation, so identifying membership in that group may support a much more confident functional assignment. Even then, the predicted function should ideally be treated as a hypothesis to be tested against additional sequence, structural, and experimental evidence.

|  |
| --- |
| **The sampling bias problem** A structurally diverse fold can appear to be functionally narrow if most of its characterised members come from a single organism or pathway; this is however a reflection of where research effort has been directed, not of the fold’s true functional range. Before concluding that ‘all proteins with fold X do function Y’, check how many independent lineages have been experimentally characterised. If characterisation is concentrated in a few model organisms, the observed functional homogeneity may be an artefact of sampling bias rather than an intrinsic property of the fold. |