# Knowledge base (not distributed)

The FAISS index is built from CSV files placed in this folder. They are **not** included in the repository.

The knowledge base combines:

1. Elvir-Lazo et al. (2024), *Update on the potential adverse effects of preoperative herbal medication use during the perioperative period* (CSV 1).
2. Elvir-Lazo et al. (2024), *Use of herbal medication in the perioperative period: Potential adverse drug interactions* (CSV 2).

Together the two guidelines cover 79 herbs (45 and 34).
3. DrugBank 5.0 content, which was accessed under an academic research licence and cannot be redistributed.

Each of the 79 herbal substances is described by five fields:

- Clinical Uses
- Mechanism(s) of Action
- Potential Adverse Perioperative Side Effects
- Potential Perioperative Drug Interactions
- Recommendations for Perioperative Management

Tables were extracted from the HTML versions of the publications.

To rebuild the index, place your CSV files here and run the notebooks in `01_knowledge_base/`.
