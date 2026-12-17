Amharic Legal RAG Demo

A narrow, evaluated Retrieval-Augmented Generation (RAG) demo for Ethiopian Federal Supreme Court cassation decisions.

Data

• Source: LawEthiopia, Federal Supreme Court Cassation Decisions
• Collected: 47 PDFs
• Clean (text layer verified): 34 PDFs (after removing 7 initial files and 6 additional scanned files)
• Rejected: 13 PDFs (scanned / no selectable Amharic text layer)
• Shortfall vs 50 target: Documented; the Federal Supreme Court (FSC) Digital Law Library is identified as the V2 supplement
• Reuse conditions: To be verified before redistribution; raw PDFs are not committed to this repository

Project Scope

• Corpus: Single narrow slice of Federal Supreme Court cassation decisions with verified text layers
• Evaluation: 50 golden QA pairs with citations (measuring Retrieval Recall@5, citation correctness, and abstention rate)
• Abstention: Returns a safe fallback message in Amharic when retrieval confidence falls below threshold
