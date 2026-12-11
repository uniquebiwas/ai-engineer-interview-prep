1. LangGraph – Intermediate Level
Q1. Suppose you are building a RAG chatbot. Sometimes retrieved documents are irrelevant. How would you design a LangGraph workflow to handle this?

Expected answer:
- Create a retrieval node to fetch documents.
- Add a grading node to evaluate document relevance.
- Use conditional edges to check retrieval quality.
- If documents are relevant, generate an answer.
- If irrelevant, rewrite the query and retrieve again.
- Add a retry limit to prevent infinite loops.
Q2. How would you maintain conversation history across multiple user interactions in LangGraph?

Expected answer:
- Maintain messages in graph state.
- Use a checkpointer to persist state.
- Associate conversations with unique thread IDs.
- Retrieve previous state when a user continues the conversation.
- Manage message history to avoid exceeding the LLM context window.
Q3. What would happen if one node in a LangGraph workflow fails? How would you handle it?

Expected answer:
- Implement exception handling.
- Add retry mechanisms for temporary failures.
- Use checkpointing to preserve workflow state.
- Route failures to an error-handling node.
- Log errors for debugging.
- Set retry limits and fallback strategies.
Q4. You need an AI agent to execute a database update, but only after administrator approval. How would you design this in LangGraph?

Expected answer:
- User submits a request.
- LLM interprets the request.
- A node prepares the database operation.
- Workflow pauses using human-in-the-loop interrupts.
- Administrator reviews the operation.
- If approved, execution continues.
- If rejected, the workflow returns an appropriate response.

2. LLM-as-a-Judge – Intermediate Level
Q1. Your LLM judge gives a score of 5/5 to an incorrect answer. How would you improve the evaluation system?

Expected answer:
- Improve the evaluation rubric.
- Provide reference answers or supporting context.
- Use explicit scoring criteria.
- Include negative examples.
- Compare against human-labeled evaluations.
- Use another judge model if necessary.
Q2. How would you compare two different LLM models using pairwise evaluation?

Expected answer:
1. Prepare a fixed evaluation dataset.
2. Generate answers using both models.
3. Pass both answers to an independent judge.
4. Ask the judge to compare correctness, relevance, and completeness.
5. Randomize answer order to reduce position bias.
6. Calculate win rate and tie rate.
7. Validate results with human evaluation.
Q3. Suppose an LLM judge consistently prefers longer answers. How would you identify and solve this problem?

Expected answer:
- Identify verbosity bias.
- Test short and long answers with equivalent correctness.
- Add conciseness to the rubric.
- Explicitly instruct the judge to prioritize accuracy.
- Compare judge decisions against human ratings.
Q4. You have 50 human-labeled examples. How would you determine whether your LLM judge is reliable?

Expected answer:
- Evaluate the same examples using the LLM judge.
- Compare human and LLM scores.
- Calculate correlation for numerical scores.
- Use Cohen's Kappa for categorical agreement.
- Analyze disagreements.
- Improve the rubric and prompt.
- Retest using held-out examples if available.

3. RAG Evaluation – Intermediate Level
Q1. Your RAG system retrieves the correct documents but still generates incorrect answers. What could be the problem?

Expected answer:
- Poor prompt design.
- Context truncation.
- Incorrect context interpretation.
- LLM hallucination.
- Conflicting retrieved documents.
- Poor generation model.
Solutions include better context formatting, grounded prompting, answer validation, and reranking.

Q2. What is the difference between Recall@K and Precision@K in retrieval systems?

Expected answer:
- Precision@K: How many of the top K retrieved documents are relevant?
- Recall@K: How many of all relevant documents were successfully retrieved in the top K?
Example:

There are 10 relevant documents in the database. The retriever returns 5 documents, of which 4 are relevant.
\[
Precision@5 = \frac{4}{5}=0.8
\]

\[
Recall@5 = \frac{4}{10}=0.4
\]

Q3. Your RAG chatbot retrieves 20 documents, but the LLM has a limited context window. How would you optimize the retrieved context?

Expected answer:
- Apply reranking.
- Remove duplicate chunks.
- Filter irrelevant documents.
- Optimize chunk size.
- Use metadata filtering.
- Select the most relevant documents.
- Summarize context when appropriate.
Q4. How would you identify whether a problem is caused by retrieval or generation?

Expected answer:
Observation	Possible problem
Relevant documents are missing	Retrieval
Irrelevant documents are returned	Retrieval
Correct context, incorrect answer	Generation
Correct answer but unsupported by context	Faithfulness
Answer doesn't address the question	Answer relevance


4. Knowledge Graph – Intermediate Level
New topic
What is a Knowledge Graph?
A Knowledge Graph represents information through entities and relationships.

For example:
- Biwas → Works At → Digital Network Solution
- Digital Network Solution → Uses → Kubernetes
- Kubernetes → Manages → Containers








relevantaudience.com


Unlike a traditional relational database, a Knowledge Graph explicitly represents relationships between entities.
Knowledge Graph Architecture and Flow
Example: Building an AI-powered company knowledge assistant.
1. Data Sources

PDFs, DOCX, websites, databases

2. Document Processing

Parsing, cleaning, entity extraction

3. Entity & Relationship Extraction

LLM identifies people, companies, technologies and relationships

4. Knowledge Graph Construction

Create nodes, edges and properties

5. Graph Database

Neo4j / other graph databases

6. Query Processing

Natural language → Graph query (e.g. Cypher)

7. LLM Response Generation

Use graph results as context to answer questions


Intermediate Interview Questions
Q1. What is the difference between a traditional relational database and a Knowledge Graph?

Expected answer:
Relational Database	Knowledge Graph
Stores data in tables	Stores entities and relationships
Uses rows and columns	Uses nodes and edges
Uses SQL and joins	Uses graph queries such as Cypher
Relationships are represented through keys	Relationships are explicitly represented as edges

Q2. Imagine you have company documents containing information about employees, departments, projects, and technologies. How would you convert this information into a Knowledge Graph?

Expected answer:
1. Extract information from documents.
2. Identify entities such as employees, projects, and technologies.
3. Extract relationships.
4. Define entity types and relationship types.
5. Create nodes and edges.
6. Store the graph in Neo4j.
7. Validate relationships and remove duplicates.
Example:
(Biwas)-[:WORKS_FOR]->(Company)

(Company)-[:WORKS_ON]->(Project)

(Project)-[:USES]->(Kubernetes)


Q3. What is the difference between Vector RAG and Graph RAG?

Expected answer:
Vector RAG	Graph RAG
Retrieves semantically similar chunks	Retrieves entities and relationships
Uses embeddings	Uses graph structure
Good for document similarity	Good for connected information
Can struggle with multi-hop relationships	Can traverse multi-hop relationships

Example:

Question: Which projects use Kubernetes and belong to the fintech department?

Vector RAG may retrieve relevant paragraphs.

Graph RAG can traverse relationships between projects, technologies, and departments.

Q4. Suppose the same employee appears in 10 different documents with slightly different names. How would you prevent duplicate entities in your Knowledge Graph?

Expected answer:
- Entity resolution.
- Name normalization.
- Compare unique identifiers such as employee IDs.
- Similarity matching.
- Use LLM-assisted entity matching where appropriate.
- Merge duplicate entities after validation.

5. CrewAI – Intermediate Level
Q1. You have a research agent, analyst agent, and writer agent. How would you ensure the writer only receives validated research?

Expected answer:
- Define separate tasks.
- Research agent collects information.
- Analyst agent validates sources and findings.
- Writer agent receives the validated output.
- Add output validation before passing data between agents.
Q2. When would you use a hierarchical process instead of a sequential process in CrewAI?

Expected answer:

Use hierarchical execution when:
- Tasks require dynamic delegation.
- A manager agent needs to coordinate multiple agents.
- The workflow has different subtasks.
- Agents may need to collaborate based on intermediate results.
Use sequential execution when tasks follow a predictable order.

Q3. Suppose two agents use the same external API, but the API fails. How would you handle this?

Expected answer:
- Centralize tool configuration where appropriate.
- Implement timeout handling.
- Retry temporary failures with exponential backoff.
- Add rate limiting.
- Provide fallback mechanisms.
- Log API errors.
Q4. How would you prevent agents from generating unstructured or inconsistent outputs?

Expected answer:
- Define expected output formats.
- Use Pydantic schemas.
- Validate outputs.
- Add retry and correction mechanisms.
- Use structured task descriptions.
- Ensure downstream agents receive validated outputs.

6. LangGraph vs CrewAI – Architecture Decisions
Q1. You are building an AI application that requires five agents, conditional routing, persistent state, and human approval. Which framework would you choose? Why?

Expected answer:

LangGraph is a strong choice when fine-grained control over state, routing, persistence, and human approval is important. CrewAI could also be integrated for specialized agent collaboration.

Q2. Can a LangGraph node execute a CrewAI workflow? Explain how.

Expected answer:

Yes.
- Define a LangGraph node.
- Inside the node, invoke a CrewAI crew.
- Pass the required input.
- Receive the crew's output.
- Update LangGraph state.
- Continue execution through the graph.
Q3. Your application has a complex workflow with multiple retry paths. Why might LangGraph be a better choice?

Expected answer:
- Conditional edges.
- Cyclic execution.
- Centralized state management.
- Checkpointing.
- Human-in-the-loop support.
- Fine-grained control over workflow transitions.

7. CI/CD and Evaluation – Intermediate Level
Q1. How would you prevent a new LLM prompt from reducing the quality of your production application?

Expected answer:
- Maintain a baseline evaluation dataset.
- Run automated evaluation after prompt changes.
- Compare old and new scores.
- Define minimum quality thresholds.
- Block deployment when regression occurs.
Q2. How would you store and compare evaluation results across different model versions?

Expected answer:
- Store evaluation results in a database or experiment-tracking system.
- Record model version, prompt version, dataset version, and evaluation scores.
- Compare metrics across runs.
- Track latency and token usage.
- Generate evaluation reports.
Q3. Your application achieves 95% accuracy in testing but performs poorly in production. What might be the reasons?

Expected answer:
- Evaluation dataset is not representative.
- Production questions differ from test questions.
- Retrieval data is outdated.
- Prompt injection or unexpected inputs.
- Distribution shift.
- Model or configuration differences.
- Evaluation metrics do not capture real user satisfaction.
Q4. How would you integrate an LLM evaluation system with GitHub Actions?

Expected answer:
1. Developer pushes code.
2. GitHub Actions starts the CI pipeline.
3. Run unit and integration tests.
4. Execute a fixed LLM evaluation dataset.
5. Calculate evaluation metrics.
6. Compare scores against the baseline.
7. Fail the pipeline if thresholds are violated.
8. Allow deployment if all checks pass.



1. RAG Fundamentals – Why Do We Need RAG?
Q1. Why do we need RAG when we already have powerful LLMs like GPT or Claude?

Expected answer:

LLMs are trained on large datasets, but they may not have access to our private company documents or latest information.

RAG allows us to connect an LLM with external knowledge sources, such as PDFs, DOCX files, databases, and internal documentation.

It helps provide updated, context-specific answers without retraining the LLM.

Q2. Can we directly upload a company document to an LLM and ask questions? Why do we need RAG?

Expected answer:

Yes, we can upload documents directly to some LLMs and ask questions.

However, this approach can become expensive and inefficient when dealing with thousands of documents or frequently updated information.

RAG retrieves only relevant information instead of sending the entire document collection to the LLM every time.

Q3. What are the main limitations of using an LLM without RAG?

Expected answer:
- It may not know internal company information.
- It may provide outdated information.
- It can generate incorrect or hallucinated answers.
- It has a limited context window.
- Providing large amounts of information repeatedly can increase token costs.
Q4. Does RAG require training or fine-tuning an LLM?

Expected answer:

No. RAG generally does not require fine-tuning.

It retrieves relevant information from an external knowledge source and provides that information to an existing LLM as context.

Q5. What happens if the answer is not available in the documents provided to RAG?

Expected answer:

The system should recognize that the retrieved information is insufficient and tell the user that it cannot find the answer in the available documents rather than generating an unsupported answer.
2. Complete RAG Workflow
Q6. Explain the complete RAG pipeline from document upload to the final answer.

Expected answer:

There are two main processes.

Document ingestion:
1. User uploads a PDF or DOCX.
2. Extract text from the document.
3. Clean and preprocess the extracted text.
4. Split the text into smaller chunks.
5. Generate embeddings for each chunk.
6. Store embeddings, text, and metadata in a vector database.
User query:
1. User submits a question.
2. Convert the question into an embedding.
3. Search the vector database for similar chunks.
4. Retrieve the most relevant information.
5. Add retrieved information to the LLM prompt.
6. LLM generates the final response.
Q7. What is the difference between document ingestion and query processing?

Expected answer:

Document ingestion prepares and stores information so it can be searched later.

Query processing happens when a user asks a question. The system searches stored information, retrieves relevant content, and sends it to the LLM to generate an answer.

Q8. Why do we generate embeddings during document ingestion?

Expected answer:

We generate embeddings to convert document chunks into numerical vectors.

These vectors allow the system to search for information based on semantic meaning rather than only matching exact words.

Q9. Why do we need to store the original text along with embeddings?

Expected answer:

Embeddings are numerical representations and are not directly readable by users.

We need the original text to retrieve the actual document content and provide it to the LLM as context.

We also store metadata such as document name, page number, and document ID for citations.

Q10. Does the user query also need to be converted into an embedding? Why?

Expected answer:

Yes, in a typical vector-search RAG system, the user query is converted into an embedding using the same embedding model used for the documents.

This allows us to compare the query vector with stored document vectors and retrieve semantically similar chunks.
3. Chunking Strategies
This section is particularly important for checking practical RAG understanding.

Q11. What is chunking, and why is it important in RAG?

Expected answer:

Chunking means splitting large documents into smaller pieces of text.

It is important because:
- Large documents are difficult to process and retrieve efficiently.
- Smaller chunks allow more precise retrieval.
- It helps manage LLM context limitations.
- It reduces unnecessary information sent to the LLM.
Q12. What are the different types of chunking strategies?

Expected answer:

The common chunking strategies are:
1. Fixed-size chunking.
2. Recursive chunking.
3. Semantic chunking.
4. Structure-aware chunking.
Each strategy splits documents differently depending on their content and structure.

Q13. What is fixed-size chunking?

Expected answer:

Fixed-size chunking splits text into chunks based on a predefined size, such as 500 tokens or 1,000 characters.

For example, a 5,000-token document can be divided into ten chunks of 500 tokens each.

It is simple to implement but may split sentences or important information in the middle.








medium.com


Q14. What is recursive chunking?

Expected answer:

Recursive chunking tries to split text using different separators while preserving the document structure as much as possible.

For example:
- First, split by paragraphs.
- If paragraphs are too large, split by sentences.
- If sentences are too large, split by words.
It is generally more context-friendly than blindly splitting text at fixed positions.








datacamp.com


Q15. What is semantic chunking?

Expected answer:

Semantic chunking splits text based on meaning rather than a fixed number of characters or tokens.

It tries to keep related sentences or paragraphs together and starts a new chunk when the topic or meaning changes.

For example, information about employee leave policies should ideally stay together instead of being mixed with salary policies.








datacamp.com


Q16. What is structure-aware chunking?

Expected answer:

Structure-aware chunking uses the document's existing structure to split information.

For example:
- Headings and subheadings.
- Paragraphs.
- Tables.
- Sections.
- Bullet points.
It is especially useful for enterprise documents, technical manuals, and policy documents.








sarthakai.substack.com


Q17. Which chunking strategy would you choose for a company policy document, and why?

Expected answer:

I would prefer structure-aware or recursive chunking because company policy documents usually contain headings, sections, paragraphs, and tables.

These approaches help preserve the relationship between related information.

Q18. What happens if the chunk size is too small or too large?

Expected answer:
- Too small: Important context may be separated, and the retrieved information may be incomplete.
- Too large: Retrieval may include unnecessary information, consume more tokens, and reduce precision.
I would experiment with different chunk sizes based on document type and retrieval quality.

Q19. What is chunk overlap? Give an example.

Expected answer:

Chunk overlap means repeating a small portion of text from one chunk in the next chunk.

For example:
- Chunk 1: Tokens 1–500.
- Chunk 2: Tokens 451–950.
- Chunk 3: Tokens 901–1400.
Here, each consecutive chunk shares 50 tokens.

It helps preserve context when important information is located near chunk boundaries.

Q20. Can too much chunk overlap negatively affect RAG performance?

Expected answer:

Yes. Excessive overlap creates duplicate information, increases storage requirements, increases embedding costs, and may cause the retriever to return similar chunks repeatedly.
4. Embeddings and Vector Search
Q21. What is an embedding model, and what does it do?

Expected answer:

An embedding model converts text into numerical vectors.

These vectors represent the semantic meaning of the text and allow us to compare documents and user queries based on similarity.

Q22. What is the difference between an LLM and an embedding model?

Expected answer:

An embedding model converts text into numerical vectors for searching and comparing information.

An LLM understands the provided context and generates human-readable responses.

In RAG, the embedding model helps find relevant information, while the LLM generates the final answer.

Q23. What is cosine similarity in vector search?

Expected answer:

Cosine similarity measures how similar two vectors are by calculating the angle between them.

It helps determine how closely a document chunk matches the meaning of a user's question.

Q24. What is a vector database, and why do we use it?

Expected answer:

A vector database stores embeddings and allows us to search for similar vectors efficiently.

It helps retrieve relevant document chunks based on user queries.

Examples include ChromaDB, Qdrant, Pinecone, and FAISS.

Q25. What is the difference between keyword search and vector search?

Expected answer:

Keyword search finds exact matching words.

Vector search finds semantically similar information even when the wording is different.

For example, searching "How to reset my password?" could retrieve "Steps to recover your account credentials" through vector search.
5. Retrieval, Re-ranking and Generation
Q26. What happens after the relevant chunks are retrieved from the vector database?

Expected answer:

The retrieved chunks are added to a prompt along with the user's question and system instructions.

The LLM uses this context to generate the final response.

Q27. What is hybrid search?

Expected answer:

Hybrid search combines keyword search and vector search.

It helps retrieve information using both exact keyword matching and semantic similarity.

Q28. What is re-ranking in RAG?

Expected answer:

Re-ranking means sorting the initially retrieved chunks again based on their relevance to the user's question.

For example, the vector database retrieves 10 chunks, and a re-ranking model selects the five most relevant chunks before sending them to the LLM.

Q29. How does RAG reduce hallucinations?

Expected answer:

RAG provides external information as context to the LLM.

The LLM can use this information to generate more accurate answers rather than relying entirely on its training knowledge.

However, RAG reduces hallucinations; it does not completely eliminate them.

Q30. Why do we need citations or source references in RAG?

Expected answer:

Citations help users verify where an answer came from.

For example, an answer could include the document name, page number, or section from which the information was retrieved.
6. Practical Scenario-Based Questions
These questions help you understand whether the candidate can apply the concepts in an actual project.

Q31. You uploaded 100 PDF documents, but when a user asks a question, the chatbot retrieves irrelevant information. What would you check?

Expected answer:

I would check:
- Whether the PDF text was extracted correctly.
- Whether chunking was appropriate.
- Whether embeddings were generated correctly.
- Whether the correct embedding model was used.
- Whether vector similarity search is returning relevant chunks.
- Whether hybrid search or re-ranking could improve results.
Q32. Suppose a user asks a question whose answer is spread across two different chunks. How would you handle it?

Expected answer:

I would use chunk overlap to preserve some context between chunks.

I could also retrieve multiple relevant chunks and combine them before sending them to the LLM.

For complex questions, I might use query expansion or more advanced retrieval techniques.

Q33. Your application retrieves the correct document, but the LLM still provides an incorrect answer. What could be the reason?

Expected answer:

Possible reasons include:
- The retrieved context is incomplete.
- The prompt is unclear.
- The LLM is ignoring the provided context.
- Too much irrelevant information is included.
- The model is hallucinating.
I would inspect the actual prompt and retrieved context before changing the model.

Q34. If you upload a new version of an existing document, how would you update the RAG system?

Expected answer:

I would identify the old document version, remove or deactivate its existing chunks, extract and process the new document, generate new embeddings, and store the updated chunks.

I would also maintain document version metadata to avoid retrieving outdated information.


Part 1: Machine Learning Fundamentals
1. What is the difference between features and labels in machine learning?

Expected answer:
- Features are input variables used to train a model.
- Labels are the target values the model tries to predict.
2. What is the difference between supervised and unsupervised learning? Give one example of each.

Expected answer:
- Supervised learning uses labeled data (e.g., spam detection).
- Unsupervised learning uses unlabeled data (e.g., customer segmentation).
3. What is the difference between classification and regression?

Expected answer:
- Classification predicts categories or classes.
- Regression predicts continuous numerical values.
4. What is overfitting, and how can you prevent it?

Expected answer:
- Overfitting happens when a model performs well on training data but poorly on unseen data.
- Prevention: Cross-validation, regularization, pruning, reducing model complexity, and more training data.
5. Why do we split a dataset into training and testing sets? What is cross-validation?

Expected answer:
- Training data is used to train the model.
- Testing data evaluates performance on unseen data.
- Cross-validation evaluates the model across multiple data splits.
6. What is PCA, and why is it used in machine learning?

Expected answer:
- PCA stands for Principal Component Analysis.
- It reduces the number of dimensions while retaining as much variance as possible.
Part 2: Scikit-learn and Classification
7. What is a Pipeline in scikit-learn, and why is it useful?

Expected answer:
- It combines preprocessing and model training into one workflow.
- It helps maintain consistent preprocessing and avoid data leakage.
8. Suppose your dataset contains numerical and categorical columns. How would you preprocess them?

Expected answer:
- Numerical columns: Imputation and scaling.
- Categorical columns: Imputation and One-Hot Encoding.
- Use ColumnTransformer to apply different transformations.
9. What is GridSearchCV, and when would you use it?

Expected answer:
- It searches through different hyperparameter combinations using cross-validation.
- It helps identify suitable model parameters.
10. Explain the difference between Logistic Regression, Random Forest, and Gradient Boosting.

Expected answer:
- Logistic Regression: A linear classification algorithm.
- Random Forest: Combines multiple decision trees.
- Gradient Boosting: Builds models sequentially to correct previous errors.
11. What is the difference between precision and recall?

Expected answer:
- Precision measures how many predicted positives are actually positive.
- Recall measures how many actual positives the model correctly identifies.
12. Your model achieves 95% accuracy, but only 5% of customers actually churn. Is this a good model? Why?

Expected answer:
- Not necessarily.
- The model could predict every customer as non-churn.
- Evaluate precision, recall, F1-score, confusion matrix, and ROC-AUC.
Part 3: Decision Trees and Churn Modeling
13. How does a Decision Tree make predictions?

Expected answer:
- It splits data based on feature conditions.
- It follows decision branches until reaching a leaf node containing the prediction.
14. What are Gini impurity and entropy in Decision Trees?

Expected answer:
- Both measure the impurity or uncertainty of a node.
- They help determine the quality of a split.
15. What is pruning in Decision Trees, and why is it important?

Expected answer:
- Pruning removes unnecessary branches.
- It reduces model complexity and helps prevent overfitting.
16. Imagine you are building a customer churn prediction model. What features would you consider important?

Expected answer:
- Customer tenure.
- Monthly charges.
- Contract type.
- Payment method.
- Customer support history.
- Service usage.
17. Suppose your churn model predicts that a customer has an 85% probability of leaving. How would you interpret this result?

Expected answer:
- The model estimates an 85% probability of churn.
- It does not guarantee the customer will leave.
- The business can use this prediction to prioritize retention activities.
Part 4: FastAPI Fundamentals
18. What is FastAPI, and why would you use it for an ML application?

Expected answer:
- FastAPI is a Python web framework for building APIs.
- It allows us to expose trained ML models through HTTP endpoints.
- It supports automatic validation and API documentation.
19. What is the difference between GET and POST requests? Give an example from your Task Tracker project.

Expected answer:
- GET retrieves data, such as GET /items.
- POST submits or creates data, such as POST /items.
20. What is the difference between path parameters, query parameters, and request bodies?

Expected answer:
- Path: /items/10 – identifies a specific item.
- Query: /items?search=book – filters items.
- Request body: JSON data sent to the API, such as an item title and completion status.
21. What is Pydantic BaseModel, and why did you use it in FastAPI?

Expected answer:
- Defines the expected structure of incoming data.
- Performs automatic data validation and type checking.
- Helps generate API documentation.
22. What is Swagger UI, and how can you access it in FastAPI?

Expected answer:
- It provides interactive API documentation.
- It can be accessed through /docs.
- Developers can test API endpoints directly from the browser.
Part 5: Practical and Scenario-Based Questions
23. In your Task Tracker project, why does data disappear when you restart the FastAPI application? How would you solve this?

Expected answer:
- Because the items are stored in an in-memory list.
- Data is not persistent.
- Use a database such as SQLite or PostgreSQL.
24. How does JavaScript communicate with FastAPI when a user submits a new item through the HTML form?

Expected answer:
- JavaScript uses fetch().
- Sends a POST request with JSON data.
- FastAPI validates the request using Pydantic.
- The backend stores the item and returns a response.
- The frontend refreshes the item list using GET.
25. Suppose you have trained a customer churn model and want to make predictions through FastAPI. Explain the complete flow from receiving customer data to returning a prediction.

Expected answer:
1. Train the ML model using historical customer data.
2. Save the trained preprocessing and model pipeline.
3. Load the saved pipeline in FastAPI.
4. Receive customer information through a POST endpoint.
5. Validate the input using Pydantic.
6. Pass the data to the model for prediction.
7. Return the prediction and probability as JSON.



What is the difference between a traditional chatbot, RAG-based chatbot, and Agentic AI system?

Expected answer:
- Traditional chatbot: Responds based primarily on the model's existing knowledge and conversation context.
- RAG chatbot: Retrieves relevant external information and uses it to generate grounded responses.
- Agentic AI: Can reason through a workflow, select tools, perform actions, and coordinate multiple steps toward a goal.

How do you reduce hallucinations in a RAG application?

Expected answer:
- Improve retrieval quality.
- Use reranking.
- Provide relevant context.
- Instruct the model to answer only from provided sources.
- Return an uncertainty response when evidence is insufficient.
- Evaluate responses against a golden dataset.
- Include source citations.


What is Agentic AI, and how is it different from a normal LLM application?

Expected answer:

A normal LLM application generally receives input and generates a response. An Agentic AI system can decide what steps are needed, call tools, retrieve information, execute tasks, and use results to determine the next action.
Explain supervisor and sub-agent architecture.

Expected answer:

A supervisor agent receives the user request, breaks it into tasks, and delegates work to specialized sub-agents. Each sub-agent performs a specific task and returns its result to the supervisor, which combines the results.
Explain supervisor and sub-agent architecture.

Expected answer:

A supervisor agent receives the user request, breaks it into tasks, and delegates work to specialized sub-agents. Each sub-agent performs a specific task and returns its result to the supervisor, which combines the results.
"We are building an internal AI assistant where employees can upload company documents. How would you ensure that confidential documents are not exposed to unauthorized users?"

Expected answer:

Authentication, authorization, tenant isolation, document-level permissions, secure storage, encryption, PII masking, retrieval filtering, prompt-injection controls, and audit trails.

Real interview practice
=======================

These questions follow a typical AI Engineer interview from the opening introduction through project discussion, system design, evaluation, production readiness, and behavioral reflection.

Question 1. To start, tell me about yourself and how your experience has led you to AI engineering.

Expected answer flow:
1. Give a brief summary of your current role or professional background.
2. Connect relevant software, data, machine-learning, or AI experience to the role.
3. Choose one relevant project and explain your personal contribution and its result.
4. Close with why this AI Engineer role is a natural next step.
5. Keep it focused and conversational, usually around 60–90 seconds.

Question 2. Walk me through an AI or machine-learning project you built. What problem did it solve, and what did you personally own?

Expected answer flow:
1. State the user or business problem and how success was defined.
2. Describe the data and the end-to-end solution at a high level.
3. Explain your specific responsibilities and one important technical decision.
4. Share a metric or concrete outcome; distinguish measured results from estimates.
5. Finish with a challenge, what you learned, and what you would improve next.

Question 3. Suppose you were building a document Q&A assistant for a company. How would you design the RAG flow from document upload to the final answer?

Expected answer flow:
1. Ingest documents, extract and clean text, then split it into meaningful chunks with metadata.
2. Create embeddings and store the vectors, text, and access metadata in a searchable index.
3. At query time, authenticate the user and apply permission-aware filters before retrieval.
4. Retrieve relevant chunks, optionally combine keyword and vector search, then rerank.
5. Give the selected context and question to the LLM with instructions to stay grounded and cite sources.
6. Return the answer with citations, and say when the available evidence is insufficient.

Question 4. The RAG assistant retrieves relevant documents but still gives incorrect answers. How would you investigate and fix it?

Expected answer flow:
1. Reproduce the issue and inspect the exact query, retrieved chunks, prompt, and generated response.
2. Check whether the evidence is complete, current, correctly ordered, and within the model's context limit.
3. If retrieval is at fault, tune chunking, filters, hybrid search, or reranking and measure retrieval quality.
4. If generation is at fault, improve context formatting and grounding instructions, and require citations or abstention.
5. Test the fix on representative failure cases and a held-out evaluation set before release.

Question 5. How would you evaluate whether this AI assistant is ready for production?

Expected answer flow:
1. Build a representative, versioned test set from real user questions and reviewed expected outcomes.
2. Evaluate retrieval separately with metrics such as Recall@K and relevance, then assess answer correctness and groundedness.
3. Include human review for ambiguous or high-impact cases and check safety and access-control behavior.
4. Measure latency, failure rate, and cost alongside quality; set release thresholds.
5. Run regression checks for every prompt, model, or retrieval change, then monitor production feedback and drift.

Question 6. What would you consider before deploying an LLM-powered feature to production?

Expected answer flow:
1. Define service boundaries, expected traffic, latency targets, and graceful failure behavior.
2. Protect secrets and user data; enforce authorization at retrieval and tool boundaries.
3. Add input validation, rate limits, timeouts, retries where safe, and budget controls.
4. Log useful traces and metrics without exposing sensitive prompt or document content.
5. Roll out gradually, monitor quality and reliability, and keep a rollback path.

Question 7. Tell me about a time a technical decision or project did not go as planned. What did you do?

Expected answer flow:
1. Set the context and explain the goal you were working toward.
2. Describe the specific challenge and your responsibility without blaming others.
3. Explain the actions you took, including how you communicated and used evidence.
4. Share the outcome honestly, including what did not work.
5. End with what you learned and how it changed your approach.
