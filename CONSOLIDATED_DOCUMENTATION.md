# Claude Cookbooks - Consolidated Documentation

This document consolidates all files from the Claude Cookbooks repository into a single reference with organized headings and sections.

---

# Table of Contents

1. [Overview](#overview)
2. [Contributing Guidelines](#contributing-guidelines)
3. [Capabilities](#capabilities)
   - [Classification](#classification)
   - [Contextual Embeddings](#contextual-embeddings)
   - [Summarization](#summarization)
   - [Text to SQL](#text-to-sql)
   - [Retrieval Augmented Generation](#retrieval-augmented-generation)
4. [Claude Agent SDK](#claude-agent-sdk)
5. [Multimodal](#multimodal)
   - [Getting Started with Vision](#getting-started-with-vision)
   - [Best Practices for Vision](#best-practices-for-vision)
   - [Reading Charts, Graphs, and PowerPoints](#reading-charts-graphs-and-powerpoints)
   - [How to Transcribe Text](#how-to-transcribe-text)
   - [Using Sub-Agents](#using-sub-agents)
6. [Misc](#misc)
   - [Using Citations](#using-citations)
   - [Prompt Caching](#prompt-caching)
   - [Speculative Prompt Caching](#speculative-prompt-caching)
   - [Sampling Past Max Tokens](#sampling-past-max-tokens)
   - [Read Web Pages with Haiku](#read-web-pages-with-haiku)
7. [Third Party Integrations](#third-party-integrations)
   - [VoyageAI](#voyageai)
   - [ElevenLabs](#elevenlabs)
   - [LlamaIndex](#llamaindex)
   - [Deepgram](#deepgram)
   - [Pinecone](#pinecone)
   - [MongoDB](#mongodb)
8. [Skills](#skills)
9. [Patterns](#patterns)
   - [Agents](#agents)
10. [Tool Use](#tool-use)
11. [Python Source Files](#python-source-files)

---

# Overview

The Claude Cookbooks provide code and guides designed to help developers build with Claude, offering copy-able code snippets that you can easily integrate into your own projects.

## Prerequisites

To make the most of the examples in this cookbook, you'll need an Claude API key (sign up for free [here](https://www.anthropic.com)).

While the code examples are primarily written in Python, the concepts can be adapted to any programming language that supports interaction with the Claude API.

If you're new to working with the Claude API, we recommend starting with our [Claude API Fundamentals course](https://github.com/anthropics/courses/tree/master/anthropic_api_fundamentals) to get a solid foundation.

## Explore Further

Looking for more resources to enhance your experience with Claude and AI assistants? Check out these helpful links:

- [Anthropic developer documentation](https://docs.claude.com/claude/docs/guide-to-anthropics-prompt-engineering-resources)
- [Anthropic support docs](https://support.anthropic.com)
- [Anthropic Discord community](https://www.anthropic.com/discord)

## Table of Recipes

### Capabilities
- [Classification](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/classification): Explore techniques for text and data classification using Claude.
- [Retrieval Augmented Generation](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/retrieval_augmented_generation): Learn how to enhance Claude's responses with external knowledge.
- [Summarization](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/summarization): Discover techniques for effective text summarization with Claude.

### Tool Use and Integration
- [Tool use](https://github.com/anthropics/anthropic-cookbook/tree/main/tool_use): Learn how to integrate Claude with external tools and functions to extend its capabilities.
  - [Customer service agent](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/customer_service_agent.ipynb)
  - [Calculator integration](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/calculator_tool.ipynb)
  - [SQL queries](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/how_to_make_sql_queries.ipynb)

### Third-Party Integrations
- [Retrieval augmented generation](https://github.com/anthropics/anthropic-cookbook/tree/main/third_party): Supplement Claude's knowledge with external data sources.
  - [Vector databases (Pinecone)](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/Pinecone/rag_using_pinecone.ipynb)
  - [Wikipedia](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/Wikipedia/wikipedia-search-cookbook.ipynb/)
  - [Web pages](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/read_web_pages_with_haiku.ipynb)
- [Embeddings with Voyage AI](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/VoyageAI/how_to_create_embeddings.md)

### Multimodal Capabilities
- [Vision with Claude](https://github.com/anthropics/anthropic-cookbook/tree/main/multimodal):
  - [Getting started with images](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/getting_started_with_vision.ipynb)
  - [Best practices for vision](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/best_practices_for_vision.ipynb)
  - [Interpreting charts and graphs](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/reading_charts_graphs_powerpoints.ipynb)
  - [Extracting content from forms](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/how_to_transcribe_text.ipynb)
- [Generate images with Claude](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/illustrated_responses.ipynb): Use Claude with Stable Diffusion for image generation.

### Advanced Techniques
- [Sub-agents](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/using_sub_agents.ipynb): Learn how to use Haiku as a sub-agent in combination with Opus.
- [Upload PDFs to Claude](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/pdf_upload_summarization.ipynb): Parse and pass PDFs as text to Claude.
- [Automated evaluations](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/building_evals.ipynb): Use Claude to automate the prompt evaluation process.
- [Enable JSON mode](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/how_to_enable_json_mode.ipynb): Ensure consistent JSON output from Claude.
- [Create a moderation filter](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/building_moderation_filter.ipynb): Use Claude to create a content moderation filter for your application.
- [Prompt caching](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/prompt_caching.ipynb): Learn techniques for efficient prompt caching with Claude.

## Additional Resources

- [Anthropic on AWS](https://github.com/aws-samples/anthropic-on-aws): Explore examples and solutions for using Claude on AWS infrastructure.
- [AWS Samples](https://github.com/aws-samples/): A collection of code samples from AWS which can be adapted for use with Claude.

---

# Contributing Guidelines

Thank you for your interest in contributing to the Claude Cookbooks! This guide will help you get started with development and ensure your contributions meet our quality standards.

## Development Setup

### Prerequisites

- Python 3.11 or higher
- [uv](https://docs.astral.sh/uv/) package manager (recommended) or pip

### Quick Start

1. **Install uv** (recommended package manager):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   Or with Homebrew:
   ```bash
   brew install uv
   ```

2. **Clone the repository**:
   ```bash
   git clone https://github.com/anthropics/anthropic-cookbook.git
   cd anthropic-cookbook
   ```

3. **Set up the development environment**:
   ```bash
   # Create virtual environment and install dependencies
   uv sync --all-extras

   # Or with pip:
   pip install -e ".[dev]"
   ```

4. **Install pre-commit hooks**:
   ```bash
   uv run pre-commit install
   # Or: pre-commit install
   ```

5. **Set up your API key**:
   ```bash
   cp .env.example .env
   # Edit .env and add your Claude API key
   ```

## Quality Standards

This repository uses automated tools to maintain code quality:

### The Notebook Validation Stack

- **[nbconvert](https://nbconvert.readthedocs.io/)**: Notebook execution for testing
- **[ruff](https://docs.astral.sh/ruff/)**: Fast Python linter and formatter with native Jupyter support
- **Claude AI Review**: Intelligent code review using Claude

**Note**: Notebook outputs are intentionally kept in this repository as they demonstrate expected results for users.

### Claude Code Slash Commands

This repository includes slash commands that work in both Claude Code (for local development) and GitHub Actions CI.

**Available Commands**:
- `/link-review` - Validate links in markdown and notebooks
- `/model-check` - Verify Claude model usage is current
- `/notebook-review` - Comprehensive notebook quality check

### Before Committing

1. **Run quality checks**:
   ```bash
   uv run ruff check skills/ --fix
   uv run ruff format skills/

   uv run python scripts/validate_notebooks.py
   ```

3. **Test notebook execution** (optional, requires API key):
   ```bash
   uv run jupyter nbconvert --to notebook \
     --execute skills/classification/guide.ipynb \
     --ExecutePreprocessor.kernel_name=python3 \
     --output test_output.ipynb
   ```

### Pre-commit Hooks

Pre-commit hooks will automatically run before each commit to ensure code quality:

- Format code with ruff
- Validate notebook structure

### Notebook Best Practices

1. **Use environment variables for API keys**:
   ```python
   import os
   api_key = os.environ.get("ANTHROPIC_API_KEY")
   ```

2. **Use current Claude models**:
   - Use model aliases for better maintainability when available
   - Latest Haiku model: `claude-haiku-4-5-20251001` (Haiku 4.5)
   - Check current models at: https://docs.claude.com/en/docs/about-claude/models/overview

3. **Keep notebooks focused**:
   - One concept per notebook
   - Clear explanations and comments
   - Include expected outputs as markdown cells

4. **Test your notebooks**:
   - Ensure they run from top to bottom without errors
   - Use minimal tokens for example API calls
   - Include error handling

### Git Workflow

1. **Create a feature branch**:
   ```bash
   git checkout -b <your-name>/<feature-description>
   ```

2. **Use conventional commits**:
   ```bash
   # Format: <type>(<scope>): <subject>

   # Types:
   feat     # New feature
   fix      # Bug fix
   docs     # Documentation
   style    # Formatting
   refactor # Code restructuring
   test     # Tests
   chore    # Maintenance
   ci       # CI/CD changes
   ```

3. **Keep commits atomic**:
   - One logical change per commit
   - Write clear, descriptive messages
   - Reference issues when applicable

## Security

- Never commit API keys or secrets
- Use environment variables for sensitive data
- Report security issues privately to security@anthropic.com

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

---

# Capabilities

## Classification

### Overview

This cookbook provides a comprehensive guide to using Claude as your primary classification model. You'll learn how to craft effective prompts, handle various classification scenarios, and evaluate your classification system's performance.

### What You'll Learn

- **Basic Classification**: Set up simple binary and multi-class classifiers
- **Advanced Techniques**: Handle ambiguous cases, use confidence scores, and implement hierarchical classification
- **Evaluation**: Measure and improve your classifier's performance using industry-standard metrics
- **Best Practices**: Optimize your prompts and handle edge cases effectively

### Getting Started

The main guide is in `guide.ipynb`. It covers:

1. Setting up the Anthropic client
2. Creating basic classifiers
3. Handling multi-class scenarios
4. Implementing confidence scores
5. Dealing with ambiguous inputs
6. Evaluating classifier performance

### Evaluation Framework

The evaluation system helps you measure classifier performance:

```python
from evaluation.prompts import PROMPT
from evaluation.vectordb import VectorDB

# Use the pre-configured prompt template
# Evaluate against labeled datasets
```

### Key Python Files

- `evaluation/prompts.py` - Prompt templates for classification
- `evaluation/vectordb.py` - Vector database utilities
- `evaluation/transform.py` - Data transformation utilities

---

## Contextual Embeddings

### Overview

The Contextual Embeddings cookbook demonstrates Contextual Retrieval, an innovative technique that dramatically improves retrieval accuracy for RAG (Retrieval Augmented Generation) systems.

### What You'll Learn

- **Contextual Retrieval**: How to implement document-level context injection
- **Hybrid Search**: Combining BM25 and embedding-based retrieval
- **AWS Lambda Integration**: Deploying contextual RAG at scale

### Lambda Function Files

**lambda_function.py**:
```python
# Main entry point for AWS Lambda
# Handles contextual embedding generation
```

**inference_adapter.py**:
```python
# Adapter for model inference
# Connects to embedding models
```

**s3_adapter.py**:
```python
# S3 storage adapter
# Handles document retrieval and storage
```

---

## Summarization

### Overview

This cookbook provides a comprehensive guide to using Claude as your primary summarization model. You'll learn how to craft effective prompts, handle various summarization scenarios, and evaluate your summarization system's performance.

### What You'll Learn

- **Basic Summarization**: Set up simple document summarization
- **Advanced Techniques**: Handle long documents, extract specific information, and generate structured outputs
- **Evaluation**: Measure and improve summarization quality using standard metrics

### Evaluation Framework

**Custom Evaluators**:

- `rouge_eval.py` - ROUGE score evaluation
- `bleu_eval.py` - BLEU score evaluation
- `llm_eval.py` - LLM-based quality evaluation

**Data Files**:
- `multiple_subleases.py` - Sample sublease documents for testing

---

## Text to SQL

### Overview

This cookbook teaches you how to use Claude to convert natural language questions into SQL queries. It covers schema understanding, query generation, and error handling.

### What You'll Learn

- **Schema Understanding**: How to provide database schema to Claude
- **Query Generation**: Converting natural language to SQL
- **Error Handling**: Dealing with ambiguous or impossible queries

### Test Suite

The evaluation framework includes comprehensive tests:

- `test_simple_query.py` - Basic SELECT queries
- `test_employee_details.py` - Employee data retrieval
- `test_hierarchical_query.py` - Complex hierarchical queries
- `test_budget_allocation.py` - Budget-related queries
- `test_employee_count.py` - Aggregate count queries
- `test_average_salary.py` - Aggregate average queries
- `test_above_average_salary.py` - Subquery tests

---

## Retrieval Augmented Generation

### Overview

Retrieval-Augmented Generation (RAG) is a powerful technique that enhances Large Language Models (LLMs) like Claude by providing them with relevant context retrieved from a knowledge base. This cookbook demonstrates how to build effective RAG systems.

### What You'll Learn

- **Basic RAG Pipeline**: Setting up retrieval and generation
- **Advanced Retrieval**: Using vector databases and hybrid search
- **Evaluation**: Measuring RAG system performance

### Evaluation Framework

**Key Components**:

- `vectordb.py` - Vector database operations
- `provider_retrieval.py` - Retrieval provider implementations
- `eval_retrieval.py` - Retrieval quality evaluation
- `eval_end_to_end.py` - End-to-end RAG evaluation
- `prompts.py` - Prompt templates for RAG

---

# Claude Agent SDK

## Overview

The Claude Agent SDK provides patterns for building AI agents with Claude. It includes reference implementations for various agent types.

## Research Agent

The research agent demonstrates autonomous research capabilities:

```python
# agent.py
# Implements multi-step research workflows
# Uses tool calling for web search and data gathering
```

## Chief of Staff Agent

A comprehensive agent for executive assistance:

**Scripts**:
- `talent_scorer.py` - Score and evaluate candidates
- `hiring_impact.py` - Analyze hiring decisions
- `simple_calculation.py` - Basic calculations
- `financial_forecast.py` - Financial projections
- `decision_matrix.py` - Decision support

## Observability Agent

Monitors and analyzes system behavior:

```python
# agent.py
# Implements logging and monitoring patterns
# Tracks agent actions and outcomes
```

## Utility Functions

**agent_visualizer.py**:
```python
# Visualizes agent decision trees
# Generates flowcharts of agent actions
```

---

# Multimodal

## Getting Started with Vision

### Overview

Claude can analyze images and extract information from them. This guide covers the fundamentals of using Claude's vision capabilities.

### Loading Images

**Base64 Encoding**:
```python
import anthropic
import base64
import httpx

# Load image as base64
image_url = "https://upload.wikimedia.org/image.jpg"
image_data = base64.standard_b64encode(httpx.get(image_url).content).decode("utf-8")

# Send to Claude
message = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/jpeg",
                        "data": image_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Describe this image."
                }
            ],
        }
    ],
)
```

**URL-Based Images**:
```python
message = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "url",
                        "url": "https://example.com/image.jpg",
                    },
                },
                {
                    "type": "text",
                    "text": "What's in this image?"
                }
            ],
        }
    ],
)
```

---

## Best Practices for Vision

### Prompt Engineering for Counting

When counting objects, use specific techniques:

1. **Visual Prompting**: Add numbered markers to images
2. **Iterative Counting**: Ask Claude to count step-by-step
3. **Verification**: Request Claude to verify its count

### Multiple Images

Claude can process multiple images in a single request:

```python
messages=[
    {
        "role": "user",
        "content": [
            {"type": "image", "source": {...}},  # Image 1
            {"type": "image", "source": {...}},  # Image 2
            {"type": "text", "text": "Compare these two images."}
        ],
    }
]
```

### Few-Shot Learning with Images

Provide example image-response pairs:

```python
messages=[
    {"role": "user", "content": [example_image_1, example_prompt_1]},
    {"role": "assistant", "content": example_response_1},
    {"role": "user", "content": [example_image_2, example_prompt_2]},
    {"role": "assistant", "content": example_response_2},
    {"role": "user", "content": [actual_image, actual_prompt]},
]
```

---

## Reading Charts, Graphs, and PowerPoints

### PDF Support

Claude can process PDFs directly using the beta PDF feature:

```python
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    betas=["pdfs-2024-09-25"],  # Enable PDF beta
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "document",
                    "source": {
                        "type": "base64",
                        "media_type": "application/pdf",
                        "data": pdf_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Summarize this document."
                }
            ],
        }
    ],
)
```

### Chart Analysis

For charts and graphs:
1. Request structured data extraction
2. Ask for trend identification
3. Request comparisons between data points

### Slide Deck Narration

Generate narration scripts for presentations:
- Process slides sequentially
- Generate speaker notes per slide
- Maintain narrative consistency

---

## How to Transcribe Text

### Document Types Supported

- **Typed documents**: Standard printed text
- **Handwritten text**: Cursive and print handwriting
- **Forms**: Structured form data extraction
- **Organizational charts**: Hierarchy extraction to JSON

### JSON Output Format

Request structured JSON output:

```python
prompt = """
Extract all form fields and their values as JSON.
Output format:
{
  "field_name": "value",
  ...
}
"""
```

### Best Practices

1. Specify expected format clearly
2. Handle unclear/illegible text gracefully
3. Request confidence indicators when needed

---

## Using Sub-Agents

### Overview

Use faster models (like Haiku) as sub-agents for parallel processing of document pages or images.

### Pattern

```python
import asyncio
from anthropic import AsyncAnthropic

client = AsyncAnthropic()

async def process_page(page_content, page_num):
    """Process a single page with Haiku sub-agent"""
    response = await client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "image", "source": {...}},
                    {"type": "text", "text": f"Extract information from page {page_num}"}
                ],
            }
        ],
    )
    return response.content[0].text

async def process_document(pages):
    """Process all pages in parallel"""
    tasks = [process_page(page, i) for i, page in enumerate(pages)]
    results = await asyncio.gather(*tasks)
    return results
```

### Benefits

- Reduced latency through parallelization
- Lower cost with Haiku for simple tasks
- Scalable to large documents

---

# Misc

## Using Citations

### Overview

The Citations API allows Claude to cite specific sources from provided documents, enabling verifiable responses.

### Citation Types

**Character Location** (for plain text):
```python
{
    "type": "char_location",
    "cited_text": "The exact quoted text",
    "document_index": 0,
    "start_char_index": 100,
    "end_char_index": 150
}
```

**Page Location** (for PDFs):
```python
{
    "type": "page_location",
    "cited_text": "The exact quoted text",
    "document_index": 0,
    "page_number": 5
}
```

**Content Block Location** (for custom content):
```python
{
    "type": "content_block_location",
    "cited_text": "The exact quoted text",
    "document_index": 0,
    "content_block_index": 2
}
```

### Usage

```python
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "document",
                    "source": {
                        "type": "text",
                        "media_type": "text/plain",
                        "data": document_content,
                    },
                    "citations": {"enabled": True}
                },
                {
                    "type": "text",
                    "text": "Summarize this document with citations."
                }
            ],
        }
    ],
)
```

---

## Prompt Caching

### Overview

Prompt caching stores and reuses context within your prompt, reducing latency by >2x and costs up to 90%.

### Single Turn Caching

```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": "<book>" + book_content + "</book>",
                "cache_control": {"type": "ephemeral"},
            },
            {"type": "text", "text": "What is the title?"},
        ],
    }
]

response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=300,
    messages=messages,
)
```

### Multi-Turn Caching

```python
class ConversationHistory:
    def __init__(self):
        self.turns = []

    def add_turn_user(self, content):
        self.turns.append({
            "role": "user",
            "content": [{
                "type": "text",
                "text": content,
                "cache_control": {"type": "ephemeral"}
            }]
        })

    def add_turn_assistant(self, content):
        self.turns.append({
            "role": "assistant",
            "content": [{"type": "text", "text": content}]
        })
```

### Cache Statistics

```python
# Check cache usage in response
input_tokens_cache_read = response.usage.cache_read_input_tokens
input_tokens_cache_create = response.usage.cache_creation_input_tokens
```

---

## Speculative Prompt Caching

### Overview

Warm the cache while users are typing to dramatically reduce time-to-first-token (TTFT).

### Pattern

```python
async def speculative_caching_demo():
    client = AsyncAnthropic()

    # Prepare large context
    initial_message = {
        "role": "user",
        "content": [{
            "type": "text",
            "text": large_context,
            "cache_control": {"type": "ephemeral"}
        }]
    }

    # Start cache warming while user types
    cache_task = asyncio.create_task(
        sample_one_token(client, [initial_message])
    )

    # Simulate user typing
    await asyncio.sleep(3)
    user_question = "What is X?"

    # Ensure cache is warm
    await cache_task

    # Now query with warm cache
    cached_message = copy.deepcopy(initial_message)
    cached_message["content"].append({
        "type": "text",
        "text": user_question
    })

    response = await client.messages.create(
        messages=[cached_message],
        model=MODEL,
        **args,
    )
```

### Results

- TTFT Improvement: ~90% faster
- Total Time Improvement: ~70% faster

---

## Sampling Past Max Tokens

### Overview

Get responses longer than max_tokens by using prefill continuation.

### Pattern

```python
# First request - gets cut off at max_tokens
message = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": prompt}],
)

# Check if cut off
if message.stop_reason == "max_tokens":
    # Continue from where it left off
    message2 = client.messages.create(
        model="claude-sonnet-4-5",
        max_tokens=4096,
        messages=[
            {"role": "user", "content": prompt},
            {"role": "assistant", "content": message.content[0].text},
        ],
    )

    # Combine responses
    full_response = message.content[0].text + message2.content[0].text
```

### Note

This approach results in being charged twice for input tokens, but output tokens are not double-charged.

---

## Read Web Pages with Haiku

### Overview

Fetch and summarize web page content using Claude Haiku.

### Pattern

```python
import requests
from anthropic import Anthropic

client = Anthropic()

# Fetch web content
url = "https://example.com/article"
response = requests.get(url)
page_content = response.text

# Summarize with Haiku
prompt = f"<content>{page_content}</content>Summarize this web page."

response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": prompt}]
)

summary = response.content[0].text
```

---

# Third Party Integrations

## VoyageAI

### How to Create Embeddings

VoyageAI provides high-quality embeddings optimized for retrieval tasks.

```python
import voyageai

vo = voyageai.Client()

# Create embeddings
result = vo.embed(
    texts=["Document text here"],
    model="voyage-large-2"
)

embeddings = result.embeddings
```

---

## ElevenLabs

### Voice Assistant WebSocket

Stream voice interactions with Claude using ElevenLabs.

**stream_voice_assistant_websocket.py**:
```python
# WebSocket-based voice streaming
# Connects Claude responses to ElevenLabs TTS
# Enables real-time voice conversations
```

---

## LlamaIndex

### Integration

Use LlamaIndex for document indexing and retrieval with Claude.

```python
from llama_index import VectorStoreIndex, SimpleDirectoryReader
from llama_index.llms import Anthropic

# Set up Claude as LLM
llm = Anthropic(model="claude-sonnet-4-5")

# Load documents
documents = SimpleDirectoryReader("data").load_data()

# Create index
index = VectorStoreIndex.from_documents(documents)

# Query with Claude
query_engine = index.as_query_engine(llm=llm)
response = query_engine.query("What is...")
```

---

## Deepgram

### Speech-to-Text Integration

Use Deepgram for audio transcription with Claude analysis.

```python
from deepgram import DeepgramClient

# Transcribe audio
dg_client = DeepgramClient()
response = dg_client.listen.prerecorded.v("1").transcribe_file(audio_file)

# Analyze with Claude
transcript = response.results.channels[0].alternatives[0].transcript
```

---

## Pinecone

### RAG with Pinecone

Vector storage for retrieval-augmented generation.

```python
import pinecone
from anthropic import Anthropic

# Initialize Pinecone
pinecone.init(api_key="...")
index = pinecone.Index("documents")

# Query similar documents
results = index.query(query_embedding, top_k=5)

# Use with Claude
context = "\n".join([r.metadata["text"] for r in results.matches])
```

---

## MongoDB

### Document Storage

Use MongoDB for document storage with Claude RAG.

```python
from pymongo import MongoClient

client = MongoClient("...")
db = client.documents

# Store with embeddings
db.articles.insert_one({
    "text": document_text,
    "embedding": embedding_vector
})

# Retrieve similar
results = db.articles.aggregate([
    {
        "$vectorSearch": {
            "queryVector": query_embedding,
            "path": "embedding",
            "numCandidates": 100,
            "limit": 5
        }
    }
])
```

---

# Skills

## Overview

Skills are reusable components for common Claude tasks.

## CLAUDE.md

Project-specific instructions for Claude Code when working in this repository.

## Utility Functions

**skill_utils.py**:
```python
# Common utilities for skill implementation
# Helper functions for prompt construction
```

**file_utils.py**:
```python
# File handling utilities
# Read/write operations for skills
```

## Custom Skills

### Applying Brand Guidelines

**validate_brand.py**:
```python
# Validate content against brand guidelines
# Check tone, terminology, and style
```

**apply_brand.py**:
```python
# Apply brand transformations to content
# Ensure consistency with brand voice
```

### Analyzing Financial Statements

**calculate_ratios.py**:
```python
# Calculate financial ratios from statements
# Liquidity, profitability, efficiency metrics
```

**interpret_ratios.py**:
```python
# Interpret calculated ratios
# Provide analysis and recommendations
```

### Creating Financial Models

**dcf_model.py**:
```python
# Discounted Cash Flow model implementation
# Valuation calculations
```

**sensitivity_analysis.py**:
```python
# Sensitivity analysis for financial models
# Scenario planning and risk assessment
```

---

# Patterns

## Agents

### Overview

Agent patterns for autonomous task execution with Claude.

### Prompt Templates

The agents directory includes XML-based prompt templates for different agent types:

- Research agents
- Task execution agents
- Multi-step reasoning agents

### Utility Functions

**util.py**:
```python
# Agent utility functions
# State management
# Tool execution helpers
```

---

# Tool Use

## Memory Tool

### Overview

Persistent memory for Claude conversations.

**memory_tool.py**:
```python
# Implements persistent memory storage
# Store and retrieve conversation context
# Manage memory across sessions
```

### Demo Application

**demo_helpers.py**:
```python
# Helper functions for memory demo
```

**code_review_demo.py**:
```python
# Demonstrates memory-enabled code review
# Remembers previous review context
```

### Sample Code Examples

The memory demo includes sample code files for testing:

- `web_scraper_v1.py`
- `sql_query_builder.py`
- `data_processor_v1.py`
- `cache_manager.py`
- `api_client_v1.py`

### Tests

**test_memory_tool.py**:
```python
# Unit tests for memory functionality
# Validates storage and retrieval
```

---

# Python Source Files

## Scripts

### validate_notebooks.py

Validates notebook structure and content:
- Checks cell outputs
- Validates markdown formatting
- Ensures API key handling

### validate_all_notebooks.py

Batch validation of all notebooks in repository.

### detect-secrets/plugins.py

Custom plugins for secret detection in notebooks.

---

# Configuration Files

## pyproject.toml

Project configuration including:
- Dependencies
- Development tools
- Build settings

## .pre-commit-config.yaml

Pre-commit hook configuration for:
- Code formatting
- Linting
- Secret detection

---

# Repository Statistics

- **Total Files**: 349
- **Jupyter Notebooks**: 59
- **Python Files**: 57
- **Markdown Files**: 47
- **Image Files**: 76
- **Data Files**: 30+

---

# License

This project is licensed under the MIT License.

---

*Generated from Claude Cookbooks repository*
