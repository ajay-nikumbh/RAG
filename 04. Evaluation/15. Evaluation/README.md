<div align="center">

# 15 · Evaluation

<img src="https://img.shields.io/badge/Chapters-21-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-21-10B981?style=for-the-badge" alt="done"/>

**Measuring retrieval and generation, and finding where a wrong answer came from.**

</div>

<p align="center"><a href="../../03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/README.md">Previous group: 14 Advanced RAG Architectures</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 04: Evaluation</a> | <a href="../../05.%20Production/16.%20Production%20RAG/README.md">Next group: 16 Production RAG</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 04"]
        direction LR
        n1["01 RAG<br/>Evaluation<br/>Fundamentals"] --> n2["02 Precision at<br/>K and Recall at<br/>K"] --> n3["03 Precision at<br/>K and Recall at<br/>K Numericals"] --> n4["04 Hit Rate<br/>Success at K"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["05 to 08"]
        direction LR
        n5["05 Hit Rate<br/>Success at K<br/>Numericals"] --> n6["06 MRR Mean<br/>Reciprocal Rank"] --> n7["07 MRR Mean<br/>Reciprocal Rank<br/>Numericals"] --> n8["08 MAP Mean<br/>Average<br/>Precision"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["09 to 12"]
        direction LR
        n9["09 MAP Mean<br/>Average<br/>Precision<br/>Numericals"] --> n10["10 NDCG"] --> n11["11 NDCG<br/>Numericals"] --> n12["12 Compare<br/>Retrieval<br/>Strategies"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R3["13 to 16"]
        direction LR
        n13["13 Compare<br/>Retrieval<br/>Strategies<br/>Numericals"] --> n14["14 Generation<br/>Metrics"] --> n15["15 Generation<br/>Metrics<br/>Numericals"] --> n16["16 RAG<br/>Evaluation<br/>Frameworks"]
    end
    style R3 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R4["17 to 20"]
        direction LR
        n17["17 RAG<br/>Evaluation<br/>Frameworks<br/>Numericals"] --> n18["18 Synthetic<br/>Evaluation<br/>Datasets"] --> n19["19 Synthetic<br/>Evaluation<br/>Datasets<br/>Numericals"] --> n20["20 Failure<br/>Analysis and<br/>Retrieval<br/>Debugging"]
    end
    style R4 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R5["21 to 21"]
        direction LR
        n21["21 Failure<br/>Analysis and<br/>Retrieval<br/>Debugging<br/>Numericals"]
    end
    style R5 fill:#F8FAFC,stroke:#CBD5E1
    R0 --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> R5
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><a href="01.%20RAG%20Evaluation%20Fundamentals/notes/01.%20RAG%20Evaluation%20Fundamentals.md"><b>RAG Evaluation Fundamentals</b></a></td><td>Why evaluating RAG is hard; offline vs online evaluation; retrieval evaluation basics; Relevance labels, offline evaluation, metric selection</td><td align="center">Medium</td><td align="center"><a href="01.%20RAG%20Evaluation%20Fundamentals/notes/01.%20RAG%20Evaluation%20Fundamentals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">02</td><td><a href="02.%20Precision%20at%20K%20and%20Recall%20at%20K/notes/02.%20Precision%20at%20K%20and%20Recall%20at%20K.md"><b>Precision at K and Recall at K</b></a></td><td>Precision@K, Recall@K, worked examples; Precision@K, Recall@K, Hit rate, MRR, MAP, NDCG derived and computed by hand</td><td align="center">High</td><td align="center"><a href="02.%20Precision%20at%20K%20and%20Recall%20at%20K/notes/02.%20Precision%20at%20K%20and%20Recall%20at%20K.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">03</td><td><a href="03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals/notes/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals.md"><b>Precision at K and Recall at K Numericals</b></a></td><td>Easy, medium and hard numerical problems on Precision@K and Recall@K, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals/notes/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">04</td><td><a href="04.%20Hit%20Rate%20Success%20at%20K/notes/04.%20Hit%20Rate%20Success%20at%20K.md"><b>Hit Rate Success at K</b></a></td><td>Hit rate, Success@K, when a single hit is enough</td><td align="center">Medium</td><td align="center"><a href="04.%20Hit%20Rate%20Success%20at%20K/notes/04.%20Hit%20Rate%20Success%20at%20K.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05</td><td><a href="05.%20Hit%20Rate%20Success%20at%20K%20Numericals/notes/05.%20Hit%20Rate%20Success%20at%20K%20Numericals.md"><b>Hit Rate Success at K Numericals</b></a></td><td>Easy, medium and hard numerical problems on Hit Rate and Success@K, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="05.%20Hit%20Rate%20Success%20at%20K%20Numericals/notes/05.%20Hit%20Rate%20Success%20at%20K%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">06</td><td><a href="06.%20MRR%20Mean%20Reciprocal%20Rank/notes/06.%20MRR%20Mean%20Reciprocal%20Rank.md"><b>MRR Mean Reciprocal Rank</b></a></td><td>Reciprocal rank, MRR across queries</td><td align="center">High</td><td align="center"><a href="06.%20MRR%20Mean%20Reciprocal%20Rank/notes/06.%20MRR%20Mean%20Reciprocal%20Rank.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">07</td><td><a href="07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals/notes/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals.md"><b>MRR Mean Reciprocal Rank Numericals</b></a></td><td>Easy, medium and hard numerical problems on MRR, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals/notes/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">08</td><td><a href="08.%20MAP%20Mean%20Average%20Precision/notes/08.%20MAP%20Mean%20Average%20Precision.md"><b>MAP Mean Average Precision</b></a></td><td>Average precision, MAP across queries</td><td align="center">Medium</td><td align="center"><a href="08.%20MAP%20Mean%20Average%20Precision/notes/08.%20MAP%20Mean%20Average%20Precision.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">09</td><td><a href="09.%20MAP%20Mean%20Average%20Precision%20Numericals/notes/09.%20MAP%20Mean%20Average%20Precision%20Numericals.md"><b>MAP Mean Average Precision Numericals</b></a></td><td>Easy, medium and hard numerical problems on MAP, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="09.%20MAP%20Mean%20Average%20Precision%20Numericals/notes/09.%20MAP%20Mean%20Average%20Precision%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">10</td><td><a href="10.%20NDCG/notes/10.%20NDCG.md"><b>NDCG</b></a></td><td>Graded relevance, DCG, IDCG, NDCG@K</td><td align="center">High</td><td align="center"><a href="10.%20NDCG/notes/10.%20NDCG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">11</td><td><a href="11.%20NDCG%20Numericals/notes/11.%20NDCG%20Numericals.md"><b>NDCG Numericals</b></a></td><td>Easy, medium and hard numerical problems on DCG, IDCG and NDCG, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="11.%20NDCG%20Numericals/notes/11.%20NDCG%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">12</td><td><a href="12.%20Compare%20Retrieval%20Strategies/notes/12.%20Compare%20Retrieval%20Strategies.md"><b>Compare Retrieval Strategies</b></a></td><td>BM25 vs dense vs weighted vs RRF vs reranker on Recall, MRR, NDCG, latency, cost</td><td align="center">Medium</td><td align="center"><a href="12.%20Compare%20Retrieval%20Strategies/notes/12.%20Compare%20Retrieval%20Strategies.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">13</td><td><a href="13.%20Compare%20Retrieval%20Strategies%20Numericals/notes/13.%20Compare%20Retrieval%20Strategies%20Numericals.md"><b>Compare Retrieval Strategies Numericals</b></a></td><td>Easy, medium and hard numerical problems on comparing retrieval strategies, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="13.%20Compare%20Retrieval%20Strategies%20Numericals/notes/13.%20Compare%20Retrieval%20Strategies%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14</td><td><a href="14.%20Generation%20Metrics/notes/14.%20Generation%20Metrics.md"><b>Generation Metrics</b></a></td><td>Faithfulness, groundedness, hallucination rate</td><td align="center">Medium</td><td align="center"><a href="14.%20Generation%20Metrics/notes/14.%20Generation%20Metrics.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15</td><td><a href="15.%20Generation%20Metrics%20Numericals/notes/15.%20Generation%20Metrics%20Numericals.md"><b>Generation Metrics Numericals</b></a></td><td>Easy, medium and hard numerical problems on generation and end-to-end metrics, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="15.%20Generation%20Metrics%20Numericals/notes/15.%20Generation%20Metrics%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">16</td><td><a href="16.%20RAG%20Evaluation%20Frameworks/notes/16.%20RAG%20Evaluation%20Frameworks.md"><b>RAG Evaluation Frameworks</b></a></td><td>RAGAS, DeepEval, TruLens, LLM-as-a-judge</td><td align="center">Medium</td><td align="center"><a href="16.%20RAG%20Evaluation%20Frameworks/notes/16.%20RAG%20Evaluation%20Frameworks.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">17</td><td><a href="17.%20RAG%20Evaluation%20Frameworks%20Numericals/notes/17.%20RAG%20Evaluation%20Frameworks%20Numericals.md"><b>RAG Evaluation Frameworks Numericals</b></a></td><td>Easy, medium and hard numerical problems on LLM judges and evaluation frameworks, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="17.%20RAG%20Evaluation%20Frameworks%20Numericals/notes/17.%20RAG%20Evaluation%20Frameworks%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">18</td><td><a href="18.%20Synthetic%20Evaluation%20Datasets/notes/18.%20Synthetic%20Evaluation%20Datasets.md"><b>Synthetic Evaluation Datasets</b></a></td><td>Generating ground truth, hard negatives, evaluation-set design</td><td align="center">Medium</td><td align="center"><a href="18.%20Synthetic%20Evaluation%20Datasets/notes/18.%20Synthetic%20Evaluation%20Datasets.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">19</td><td><a href="19.%20Synthetic%20Evaluation%20Datasets%20Numericals/notes/19.%20Synthetic%20Evaluation%20Datasets%20Numericals.md"><b>Synthetic Evaluation Datasets Numericals</b></a></td><td>Easy, medium and hard numerical problems on golden and synthetic datasets, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="19.%20Synthetic%20Evaluation%20Datasets%20Numericals/notes/19.%20Synthetic%20Evaluation%20Datasets%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">20</td><td><a href="20.%20Failure%20Analysis%20and%20Retrieval%20Debugging/notes/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging.md"><b>Failure Analysis and Retrieval Debugging</b></a></td><td>Attributing a wrong answer to ingestion, retrieval or generation; retrieval debugging; Failure modes, diagnostic logging per stage, debugging retrieval</td><td align="center">High</td><td align="center"><a href="20.%20Failure%20Analysis%20and%20Retrieval%20Debugging/notes/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">21</td><td><a href="21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals/notes/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals.md"><b>Failure Analysis and Retrieval Debugging Numericals</b></a></td><td>Easy, medium and hard numerical problems on failure analysis, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals/notes/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>
