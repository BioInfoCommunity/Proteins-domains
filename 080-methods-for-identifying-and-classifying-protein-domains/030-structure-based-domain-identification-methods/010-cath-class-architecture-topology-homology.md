---
layout: default
title: 'CATH – Class, Architecture, Topology, Homology'
---

# CATH – Class, Architecture, Topology, Homology

CATH is a hierarchical structural classification database, developed in 1997 (Orengo et al., 1997), that assigns domains to the structures in the Protein Data Bank (PDB). Domains in CATH are classified into the following hierarchical levels: them into a four-level hierarchy (Orengo et al., 1997).

The four levels of the CATH hierarchy, which give the database its name, are:

* **Class (C)**: The broadest level. Domains are placed into one of four classes based on the overall composition of their secondary structures:
  + predominantly α-helical (Class 1)
  + predominantly β-sheet (Class 2)
  + Alpha and Beta (Class 3), and
  + few secondary structures (Class 4).
* **Architecture (A)**: Describes the overall shape and arrangement of secondary structure elements in three-dimensional space, independent of how they are connected to one another in the sequence. For example, the ‘β-Sandwich’ architecture describes two antiparallel β-sheets facing each other, regardless of the connectivity between them.
* **Topology (T)**: This level specifies both the arrangement *and* the connectivity of secondary structures, the order in which they appear in the sequence and how they are linked. Two domains with the same architecture but different topologies have the same overall shape but different internal wiring. The topology level most closely corresponds to what structural biologists commonly mean by ‘fold’.
* **Homologous Superfamily (H)**: Groups domains believed to share a common evolutionary ancestor, based on structural and sometimes sequence similarity. Members of the same superfamily share a conserved structural core but may have diverged significantly in sequence and function. Importantly, members of the same superfamily can sometimes perform completely different biological functions, as the fold does not uniquely determine function.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/proteins-domains/wp-content/uploads/sites/317/2026/03/cath_classification.png"
       alt=""
       width="500"
       height="500"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Schematic representation of the three top levels of the CATH structural classification hierarchy.</figcaption>

CATH also defines Functional Families (FunFams), sub-clusters within each homologous superfamily that group together domains with similar function, on the basis of differentially conserved specificity-determining positions (SDPs). FunFams are particularly useful for functional annotation because they provide a more granular prediction than the superfamily level: rather than saying “this domain is in the Rossmann-fold superfamily” (which encompasses hundreds of enzymes with different substrates), a FunFam assignment might predict “this domain belongs to the NAD-dependent alcohol dehydrogenase sub-family.”

CATH 4.4., the most recent version of the database, assigns domains to the structures in the Protein Data Bank (PDB) and AlphaFold Protein Structure Database (AFDB) ([Waman VP et al., 2025](https://www.sciencedirect.com/science/article/pii/S0022283624001463?__cf_chl_f_tk=DrbEq6z6mwB0rAhLWaSOTR.cUzI6dIlaCU8h1ZXGVdg-1783335903-1.0.1.1-DUqkXh7TrHpFDmt0F4MaWKddKzUyr4uhMA4ByVPg61o#s0045)).

### **Further resources**

* Visit this EMBL-EBI course for an [Introduction to the CATH database](https://www.ebi.ac.uk/training/online/courses/introduction-to-cath-database/).

* Explore CATH website at [https://www.cathdb.info](https://www.cathdb.info/).

* Explore TED website [https://ted.cathdb.info](https://ted.cathdb.info/).

When to use CATH

CATH is particularly useful when you want to explore structural relationships between protein domains; for example, to examine how domains are grouped into topologies at the T level, or to investigate the structural diversity within an evolutionary superfamily. While these groupings provide a useful framework for organising protein structure space, it is important to note that boundaries between folds are not always sharply defined.

CATH is also valuable for identifying evolutionary relationships that may not be detectable from sequence alone. Because protein structure is generally more conserved than sequence, domains can share a common ancestor even when sequence similarity has diverged beyond the range of reliable sequence-based methods.

Finally, CATH provides a useful framework for functional annotation at sub-superfamily resolution. Once a domain has been assigned to a homologous superfamily, its FunFam classification can help refine functional predictions, although such assignments should still be interpreted with appropriate caution.