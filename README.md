# Detecting unsupported spans in RAG answers
A RAG system can be used to retrieve passages to a language model. Despite this, the LLM's answer can still contain unsupported claims. We aim to examine the answer after generation and identify the specific words or phrases that the supplied passages do not support. Unsupported here means absent from the suplied evidence and not necessarily false in the real world. Spans are more informative than response level warnings that an answer contains a problem. In this project we investigate: 
- How an evidence-aware BiLSTM-CRF compares with an evidence-aware BERT model.
- Whether providing passages improves BERT’s performance compared with giving it only the question and answer.

## Run the project
Create and activate the environment:
```bash
conda env create -f environment.yml
conda activate ragtruth
```
