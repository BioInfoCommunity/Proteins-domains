---
layout: default
title: 'InterPro: an integrated protein annotation resource'
---

# InterPro: an integrated protein annotation resource

[**InterPro**](https://www.ebi.ac.uk/interpro/) is an integrated protein annotation resource that combines predictive models (known as **signatures**) from **13 member databases** into a single resource for protein sequence analysis. These member databases include [CATH-Gene3D](https://www.cathdb.info/), [CDD](https://www.ncbi.nlm.nih.gov/cdd), [HAMAP](https://hamap.expasy.org/), [NCBIFAM](https://www.ncbi.nlm.nih.gov/genome/annotation_prok/evidence/), [PANTHER](https://pantherdb.org/), [Pfam](https://www.ebi.ac.uk/interpro/entry/pfam/#table), [PIRSF](https://proteininformationresource.org/pirsf/), [PRINTS](https://interpro-documentation.readthedocs.io/en/latest/prints.html), [PROSITE](https://prosite.expasy.org/), [SMART](https://smart.embl.de/smart/change_mode.cgi), [SFLD](http://sfld.rbvi.ucsf.edu/archive/django/index.html), and [SUPERFAMILY](https://supfam.mrc-lmb.cam.ac.uk/). Each member database specialises in identifying particular protein features, such as families, domains, functional sites, repeats, intrinsically disordered regions, or evolutionary relationships ([Blum, M., *et al*., 2025](https://academic.oup.com/nar/article/53/D1/D444/7905301)).

By integrating these complementary predictive models, InterPro provides a single point of access for protein annotation. Rather than searching multiple databases independently, users can query InterPro to obtain a unified view of the signatures that match a protein sequence. When multiple member databases identify the same biological feature, InterPro groups these signatures into a single InterPro entry with an integrated functional description, reducing redundancy and increasing confidence in the annotation.

A major component of InterPro is the mapping of [**Gene Ontology (GO)**](https://geneontology.org/docs/ontology-documentation/) terms to InterPro entries. When a protein sequence matches an InterPro entry, the associated GO annotations can be transferred to that protein, enabling large-scale functional annotation of genomes and proteomes.