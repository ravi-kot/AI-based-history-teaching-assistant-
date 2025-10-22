+------------------------------+
|         User (UI)            |
|   Streamlit web + Android    |
+---------------+--------------+
                |  (asks Q)
                v
        +-------+--------+
        |  Question text |
        +-------+--------+
                |
                |                      (user uploads PDFs)
                |           +-------------------------------+
                |           |  Upload PDFs                  |
                |           +---------------+---------------+
                |                           |
                |                           v
                |                 +---------+---------+
                |                 |  PDF Preprocess  |
                |                 |  (split→chunk→   |
                |                 |   clean text)    |
                |                 +---------+---------+
                |                           |
                |                           v
                |                 +---------+---------+
                |                 |  Embed chunks     |
                |                 +---------+---------+
                |                           |
                |                           v
                |                 +---------+---------+
                |                 | Session FAISS     |
                |                 |   (PDF index)     |
                |                 +---------+---------+
                |                           ^
                |                           |
                v                           |
+---------------+---------------+           |
|           Dual Retrieval      |           |
|                               |           |
|  1) Global FAISS (Beevor)     +-----------+
|  2) Session FAISS (PDF)       |
+---------------+---------------+
                |
      (MMR; per-index top-k;
       merge & dedupe; re-rank)
                v
        +-------+--------+
        | Combined       |
        |   Context      |
        +-------+--------+
                |
                v
+---------------+---------------+
|   LLM Prompt (RAG)            |
| - System: grounding, rules    |
| - Human: Q + Context          |
+---------------+---------------+
                |
                v
        +-------+--------+
        |   LLM Answer   |
        +-------+--------+
                |
                v
        +-------+--------+
        | UI renders     |
        | chat & sources |
        +----------------+


