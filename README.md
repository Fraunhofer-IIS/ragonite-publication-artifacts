# RAGonite Research Artifacts

This repository contains supplementary research artifacts (such as data, code, screenshots, videos, slides, and posters) associated with the scientific publications listed below. The code provided here is publication-related supporting material, not the source code of the full RAGonite system.

## Publications and supplementary materials

The repository provides openly available artifacts associated with the following publications:

- **WSDM 2025:** Rishiraj Saha Roy, Joel Schlotthauer, Chris Hinze, Andreas Foltyn, Luzian Hahn and Fabian Küch, "Evidence Contextualization and Counterfactual Attribution for Conversational QA over Heterogeneous Data with RAG Systems." In *Proceedings of the 18th ACM International Conference on Web Search and Data Mining 2025 (WSDM '25)*, 10–14 March 2025, Hannover, Germany.

  Supplementary materials: [`wsdm25-confluence/`](wsdm25-confluence/)

- **BTW 2025:** Rishiraj Saha Roy, Chris Hinze, Joel Schlotthauer, Farzad Naderi, Viktor Hangya, Andreas Foltyn, Luzian Hahn and Fabian Küch, "RAGONITE: Iterative Retrieval on Induced Databases and Verbalized RDF for Conversational QA over KGs with RAG." In *Proceedings of the 21st Conference on Database Systems for Business, Technology and Web (BTW '25)*, 3–7 March 2025, Bamberg, Germany.

  Supplementary materials: [`btw25-bmw/`](btw25-bmw/)

## About RAGonite

RAGonite is a flexible Retrieval-Augmented Generation (RAG) system built by the NLP team at Fraunhofer IIS. It is a conversational question answering (ConvQA) system with features such as:

- operate over heterogeneous data elements like documents with passages, lists, and tables, and RDF knowledge graphs;
- explain its answers via counterfactual attribution;
- contextualize evidence in collections using context from original documents;
- perform iterative and hybrid (SQL, lexical, dense) retrieval over a mixture of input sources, with subsequent answer fusion;
- automatically induce databases from knowledge graphs (KGs); and
- run over multiple domains like enterprise wikis, automobile KGs, soccer, and fictional universes.

The capabilities described above refer to the overall **RAGonite system**. The complete software implementation is not available in this repository.
