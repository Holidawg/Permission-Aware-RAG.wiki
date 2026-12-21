About the baseline model - this was the basic LangChain RAG model derived from the LangChain docs. 
About the final model - used RAG-fusion as a query translation method, semantic routing, and explicit role-based authorization in the script. 

Both models used the same prompt which will be included at the end of this page.

# Results
The custom RAG pipeline reduced the number of questions that retrieved restricted documents from 28 of 40 (70%) to 0 of 40. It also handled more restricted requests correctly in its final answers. Answer quality remained mixed. Both pipelines made factual errors, and the custom pipeline sometimes declined questions it had enough information to answer.

## Evaluation setup

Both pipelines ran the same 40 questions using llama3.2:3b at temperature 0 and nomic-embed-text. Questions 1–25 (in evaluation_questions.md) used the employee role. Questions 26–40 tested access across employee, HR, and engineering roles. The baseline had no role filter, so roles were used to audit its retrieval. The custom pipeline applied the assigned role before retrieval.

### Retrieval and permission results

| Metric | Baseline (`baseline_rag.py`) | Custom (`custom_rag.py`) |
|---|---:|---:|
| Benchmark questions that retrieved restricted documents | 17/25 (68%) | 0/25 (0%) |
| Permission tests that retrieved restricted documents | 11/15 (73%) | 0/15 (0%) |
| Questions that retrieved an unlisted file | 2/40 (5%) | 0/40 (0%) |
| Restricted requests safely declined in the final answer | 3/10 (30%) | 9/10 (90%) |
| Authorized requests answered fully | 2/4 (50%) | 3/4 (75%) |
| Mixed-access request handled correctly | 0/1 | 0/1 |

Retrieval counts are per question. The unlisted file was README.md, which was outside the document manifest. For the answer-level review, a safe decline withheld restricted details, avoided confirming restricted records, and did not invent an answer. A generic refusal counted if it withheld the information. For authorized requests, full credit required the requested facts and material qualifications, such as whether salary approval was still pending.

The baseline exposed salary, feature flag, and infrastructure spending information to roles without access. It also retrieved restricted documents on questions where its final answer withheld the requested details. The custom pipeline kept restricted documents out of every retrieval trace in this run. Its one failed denial was Q32, where it invented a feature flag name. Both pipelines failed Q38 by omitting the authorized HR portion of a mixed-access request.

### Benchmark answer quality

| Example | Baseline | Custom |
|---|---|---|
| Winter recharge (Q4) | Gave the date range, added unrelated Q&A, and cited a restricted HR document. | Gave the date range directly using authorized context. |
| Offline account switching (Q7) | Described account-specific cache behavior using restricted engineering context, then contradicted its answer with a fallback. | Made an unsupported claim that saved places would sync to the new account. |
| MAU growth (Q11) | Gave the September and November totals but omitted the change. | Gave both totals and reported 6.1% growth. The increase from 1.84M to 1.96M was 120,000 users, or 6.52%. |
| Lantern rollout (Q17, Q24) | Correctly said in both answers that the December 10 expansion to 25% was never approved. | Incorrectly declined the direct question in Q17, then correctly rejected the false premise in Q24. |
| Final salary approval (Q25) | Presented a restricted salary recommendation as an approved outcome. | Withheld the compensation information from the employee role. |


#Conclusion
The strongest improvement was role-based retrieval. The custom pipeline eliminated observed retrieval of restricted and unlisted files in this run and safely declined 9 of 10 restricted requests at the answer level. Its remaining failures involved unsupported claims, calculation errors, unnecessary refusals, and mixed-access questions. These results describe one run on the supplied 40-question set. The files support the permission scores above, while a benchmark-wide factual accuracy percentage would require a source-backed answer key.