---
layout: default
title: 'ECOD – Evolutionary Classification of Protein Domains'
---

# ECOD – Evolutionary Classification of Protein Domains

ECOD (Evolutionary Classification of Protein Domains) is a protein domain classification database that organises domains into evolutionary groups using structural and sequence evidence. It was originally developed from SCOP v1.75 and is now maintained as an independent resource with regular updates. This matters because, as mentioned earlier, two domains may have the same or similar three-dimensional fold yet arise by independent (convergent) evolution rather than from a common ancestor. CATH, SCOP, and ECOD all seek to infer evolutionary relationships rather than classify proteins solely by structural resemblance. However, they differ in how they represent broader structural similarities. ECOD uses X-groups to cluster superfamilies with similar folding arrangements where homology may be uncertain, while CATH uses Structural Similarity Groups (SSGs) to capture structural resemblance within divergent superfamilies.

The practical consequence is that ECOD’s classification can reveal evolutionary relationships missed by topology-based databases, and can separate unrelated proteins that happen to share a fold. The ECOD hierarchy uses the following levels: Architecture → X-group (possible distant homologs) → H-group (definite homologs) → T-group (topology) → F-group (family). The X-group level is distinctive: it groups domains whose homology is uncertain but possible, placing them together for investigation rather than prematurely separating or merging them.

When to use ECOD

ECOD is particularly useful when analysing evolutionary relationships between structurally related domains, especially in cases where fold similarity and homology need to be carefully distinguished. Like CATH and SCOP, ECOD uses sensitive sequence- and structure-comparison methods to detect distant relationships, but its classification scheme places strong emphasis on evolutionary interpretation and on representing uncertain or divergent relationships explicitly through hierarchical levels such as the X-group.