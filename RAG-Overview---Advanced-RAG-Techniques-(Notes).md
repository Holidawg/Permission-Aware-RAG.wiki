**Context**

- LLMs are trained on publicly available data; their context windows are getting larger from 1K to 1M.
- Now it is possible to feed them a huge mass of private data the AI has never seen / been trained on.
- LLM can be thought of a new type of operating system

**RAG Pipeline (Retrieval Augmented Generation)** 

Question → iterate through an index of indexed documents, so they can be retrieved relative to some heuristics → retrieval of relevant documents → generate an answer. 

**Query Translation:** Translate the user’s shitty question to a better question so that it’s understandable for the RAG

**Routing**
Logical Routing: Let LLM choose the DB based on the question
Semantic Routing: embed question and choose prompt based on similarity

**Indexing: makes documents easy to retrieve**

1. Numerically represent a document as you can use vectors (fast search rather). Compress text documents into numerical representations so it can easily be searched. 
2. Split documents to fit into context windows, then compress the split and embed into a vector. Questions are embedded in the same way.
3. Numerically compare the vectors to retrieve the document relevant to the question.

**Retrieval**

Documents are embedded into the embedding space (3D vector space)
Question is embedded into the 3D vector space too, and to find what documents to retrieve we literally see which document is the most nearby in that space.

Uses K-nearest neighbors 

Screenshot 2026-12-10 at 10.27.38 PM.png

Vectorstores are the implementor of the 3D vector space  

**Generation**

Pipeline review: take documents, split them, embed each split, store it in a vector storage, take the question and embed it numerically as well, implement a search using KNN, recover relevant splits, put it into the context window, and produce the answer.

What is a prompt?

1. Question is put into a dict w 2 KV pairs using chain.invoke() - context:retriever, question:question_value
2. Then, a resulting dictionary is placed into the prompt template, consisting of the context of the question and the original question itself. This is the prompt

Screenshot 2026-12-10 at 10.43.30 PM.png

In summary, the code for the RAG pipeline:

1. Load Documents
2. Split Documents
3. Embed them into embedding space (3D vector space)
4. Define the RAG chain
    1. Put the prompt into a dictionary with keys “context” and “question”
        1. "context": retriever | format_docs, "question": RunnablePassthrough()
            1. For the context, the question is received by the retriever and the format_docs gets the documents that came back
    2. LLM generates a reply
    3. String output parser gives the reply in a plain string (what does a parser do).

**RAG Chain**

- The specific sequence of steps that runs RAG
- Recall RAG is the overall technique of fetching outside data to help an AI model write better answers

# Query Translation

Goal: Take an input user question and translate it in some way to improve retrieval

Query Translation can be seen as the first stage in an advanced RAG pipeline

- User queries can be ambiguous
- Many approaches to attacking this problem
    - Multi-query is one of them
    - Different levels of abstraction

### Multi-Query

In short: Take a question and break it down into multiple perspectives to improve the search.

1. Retrieve relevant documents for each query.
2. Pass in the retrieval chain to the RAG chain
3. Generate output based on the documents retrieved

This is used well when the question is ambiguous.

### RAG-Fusion

RAG-Fusion is another way of rewriting the question, like multi-query

1. Generate queries based on the question.
2. Each time retrieval is performed, receive a list of documents 
3. Retrieval documents go into the reciprocal ranked fusion to rank the best documents
4. Put it in the RAG chain

This chain will use more relevant documents as context depending on what is prompted, making the AI’s response more relevant

Reciprocal Ranked Fusion: take the list of list of documents, and create

Shows the generally most relevant results.

### Decomposition

This is one of the less abstract ways of query translation, as they break down the question into sub-questions (decomposing). 

Essentially builds a chain of questions and answers those questions in order to help answer the original question!

Used best when question’s answer requires multiple pieces of information.

### Step-back

This is one of the more abstract methods of query translation.

This is the opposite of decomposition, basically. It will ask a more abstract question and steps back from the original question. 

- E.g. Original question: Where was Jan Snidel born? | Step-back question: what is Jan Snidel’s personal history?

Perform retrievals on the step-back question and the normal question, and we can get contexts (documents retrieved) for both. 

This is domain-specific, for example if there’s a lot of conceptual knowledge needed, it’s important to formulate higher-level / abstract questions.

### HyDE

Questions and documents are very different text objects, which is why the question-embedding-document-embedding-similarity framework might not work. So HyDE will take the questions and map them into a document vector space using a hypothetical document.

- The generated document embedding could be closer to the actual desired document than the question’s embedding

Prompt the llm to create a hypothetical document to answer the question, put it into the retriever, then create a rag chain w this retriever. Only thing changed is the retriever.

Used to bridge a semantic gap: used well when there are short, simple questions paired against long, technical documents.

Few-shot prompting: Give AI 2-5 examples of what the output should look like within your prompt

# Routing

Happens after query translation. Route the incoming query to the best/most relevant retrieval path.

Benefits:

- Accuracy
- Lower cost and more latent: skips retrieval for general prompting
- Multi-source coverage

Logical routing

- Give an LLM of the data sources at the disposal, let the LLM reason where to route the query to

Semantic routing

- Embed the question and compute the similarity between the prompts

# Query Construction

Taking natural language and converting it into domain-specific language for one of the datasources. Takes a query and structures it so it can be applied to the metadata filters on the vectorstore. 

Metadata filters: a structured condition you attach to a similarity search so the database only returns vectors whose key-value attributes (like `tenant_id`, `date`, `department`, or `status`) match your rules

Vectorstore: system designed to store high-dimensional numerical arrays—called **embeddings**—and quickly retrieve items that are closest in meaning to a query

# Indexing

Multi-representation Indexing

Multi-Vector Retriever: create a summary of the document, embed that summary, as it will be optimized for retrieval. So when you do search, you can find that document based on this highly-optimizeed summary for retrieval 

For each document, generate a retrieval-friendly view like a summary