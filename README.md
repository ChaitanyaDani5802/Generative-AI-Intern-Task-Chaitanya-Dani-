# Gen AI Intern Task Project
## Project Name: LangGraph RAG Agent
TASK 1: LangGraph RAG Agent

Objective

To create a basic AI agent using LangGraph that answers questions from a small knowledge base using Retrieval-Augmented Generation (RAG). The goal is to demonstrate an understanding of agent workflows, RAG pipeline design, and LangGraph basics.

1. Setup and Execution (Google Colab Specific)

This agent is designed to be run within a Google Colaboratory notebook, which provides a convenient environment for experimentation and submission.

Prerequisites

A Google Account to access Colab.

A Gemini API Key.

Installation and Setup Steps

Open the Notebook: Upload the rag_agent.py script (renamed to rag_agent.ipynb if submitting as a notebook) to Google Colab.

Install Dependencies: Run the following cell in your Colab notebook to install all required libraries.

# Install dependencies
!pip install -q -r requirements.txt


Note: The requirements.txt file content should be included directly in your submission or copied into a cell.

Set Environment Variable (Recommended Secure Method):
The most secure way to set your API key in Colab is to use the Colab Secrets feature.

Click the key icon (🔑) in the left sidebar.

Create a new secret named GEMINI_API_KEY and paste your key as the value.

In the first code cell of your notebook, use the following code to load the key:

import os
from google.colab import userdata
os.environ['GEMINI_API_KEY'] = userdata.get('GEMINI_API_KEY')


Alternatively, for quick testing, you can use the interactive prompt:

import os
from getpass import getpass
os.environ["GEMINI_API_KEY"] = getpass("Enter your Gemini API Key: ")


Run the Agent:
The code itself (rag_agent.py) is designed to automatically create the necessary mock data (in the ./kb folder) and initialize the Chroma vector store upon execution.

# After setting the API key, run the agent script/cells
# Execute the setup, node definitions, and the __main__ block.


2. Agent Architecture and Workflow

Technology Stack

Agent Orchestration: LangGraph (Defines the state machine and conditional logic).

RAG Components: LangChain (Used for document loading, splitting, and prompt templates).

Vector Database: ChromaDB (Local persistence within the Colab environment's file system).

LLM & Embeddings: Gemini 2.5 Flash and GoogleGenerativeAIEmbeddings (The specified tools for generation and vector creation).

Workflow State (AgentState)

The agent's state is a dictionary that tracks the progress through the graph:
| Field | Description |
| :--- | :--- |
| user_question | The initial user query. |
| context | List of retrieved text chunks used for grounding the answer. |
| final_answer | The LLM-generated response. |
| is_relevant | Flag used for routing (ROUTE/NO_ROUTE) and reflection (VALID/INVALID). |

LangGraph Nodes (The 4 Required Steps)

Node

Function

Description

plan

plan_node

Interprets the query and uses an LLM to decide whether factual retrieval (ROUTE) is necessary or if a direct answer (NO_ROUTE) is sufficient.

retrieve

retrieve_node

Performs a similarity search against the ChromaDB vector store using the user's question to fetch relevant document context.

answer

answer_node

Generates the final response. It utilizes the retrieved context for grounding if RAG was triggered, otherwise, it answers based on general LLM knowledge.

reflect

reflect_node

Evaluation/Validation Step. Uses the LLM to check the final_answer against the user_question for relevance and completeness before the workflow ends.

3. Short Report (Required Submission Component)

(Applicant: Please write your 1-2 paragraph analysis here)

Describe how your agent works, focusing on the conditional routing implemented in the plan node and the role of the reflect node. Discuss any challenges encountered.

(Start your report here...)

(...and end your report here.)

4. Evaluation Component (Bonus)

(Applicant: Integrate your evaluation code here)

This section is reserved for code demonstrating the evaluation of the agent's output, such as using RAGAs metrics or an LLM-as-a-Judge approach.

# Example of RAGAs setup:
# from ragas import evaluate
# from datasets import Dataset
#
# # 1. Prepare data (questions, answers, contexts, ground_truths)
# # 2. Create Dataset.from_dict({...})
# # 3. Define metrics = [faithfulness, answer_relevance, context_relevance]
# # 4. results = evaluate(dataset, metrics)
#
# print("Evaluation results...")
