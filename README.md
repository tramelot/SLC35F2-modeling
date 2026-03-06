# SLC35F2 Modeling – AlphaFold-Guided Conformational Bias Design

Manuscript: Submitted to Proceedings of the National Academy of Sciences (PNAS)

Repository: RPIBioinformatics / SLC35F2-modeling

Institutional affiliations:
Rutgers Robert Wood Johnson Medical School
Rensselaer Polytechnic Institute – Center for Biotechnology and Interdisciplinary Studies

---------------------------------------------------------------------

This repository contains structural models and supporting data
associated with the manuscript:

Guiding conformational state preferences of Solute Carrier Protein 35F2
to discover differential state-specific functions with AlphaFold


# SLC35F2 Modeling – AlphaFold-Guided Conformational Bias Design
Dataset DOI: https://doi.org/10.xxxx/zenodo.xxxxxx

This repository contains structural models and supporting data associated with the manuscript:

Guiding conformational state preferences of Solute Carrier Protein 35F2
to discover differential state-specific functions with AlphaFold


AUTHORS

G.V.T. Swapna1
Anindita Sarangi1
Roland Felkner1
Gaetano T. Montelione2*
Monica J. Roth1*

1 Department of Pharmacology
  Robert Wood Johnson Medical School
  Rutgers, The State University of New Jersey
  Piscataway NJ 08854, USA

2 Department of Chemistry and Chemical Biology
  Center for Biotechnology and Interdisciplinary Sciences
  Rensselaer Polytechnic Institute
  Troy, NY 12180, USA


CORRESPONDING AUTHORS

Monica J. Roth
Email: roth@rwjms.rutgers.edu
ORCID: 0000-0002-2219-0402

Gaetano T. Montelione
Email: monteg3@rpi.edu
ORCID: 0000-0002-9440-3059


OVERVIEW

Deep learning methods can successfully model alternative conformational
states of integral membrane proteins but remain challenging for predicting
how mutations alter conformational distributions.

This study focuses on SLC35F2, a human solute carrier protein that functions as:

  • a transporter of queuine and anticancer drugs such as YM155
  • a receptor for gammaretroviral entry

Using AlphaFold-based modeling, clusters of mutations were designed to bias
the conformational equilibrium of SLC35F2 toward either outward-facing or
inward-facing structural states.

Experimental validation demonstrated that:

  • mutant proteins maintain the same subcellular localization as wild-type
    SLC35F2

  • mutants lose the ability to transport the drug YM155

  • viral entry by gammaretroviruses bearing the FeLV Env A5 isolate occurs
    only in mutants biased toward the outward-facing conformation

These results demonstrate that AlphaFold modeling can guide mutational design
to bias conformational state preferences, enabling discovery of state-specific
functional roles of solute carrier transporter proteins.


REPOSITORY CONTENTS

SLC35F2-Fig2-AFsample2/

AlphaFold sampling models used in the structural analysis presented in
Figure 2 of the manuscript.

These models illustrate alternative predicted conformational states of
SLC35F2 and were used to guide identification of mutation clusters that
bias structural state preferences.


SLC35F2-Supp-Table/

Supplementary tables referenced in the manuscript. These tables summarize
structural modeling results and related analysis supporting the conclusions
of the study.


SOFTWARE AND METHODS

Structural models were generated using AlphaFold-based modeling approaches.

Visualization and structural analysis were performed using standard
structural bioinformatics tools including:

  • AlphaFold / AlphaFold sampling
  • PyMOL
  • structural comparison tools


ASSOCIATED MANUSCRIPT

Swapna G.V.T., Sarangi A., Felkner R., Montelione G.T., Roth M.J.

Guiding conformational state preferences of Solute Carrier Protein 35F2
to discover differential state-specific functions with AlphaFold

Submitted to the Proceedings of the National Academy of Sciences (PNAS).


LICENSE

This repository is provided for academic research use.


CITATION

If you use these models or data, please cite the associated publication
once available.

