# AI Document Analysis & Summarization System

An AI-powered system for analyzing, extracting insights from, and generating concise summaries of documents at scale. Built to help teams quickly understand large volumes of text — reports, contracts, research papers, articles, and more — without reading every word.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
- [Usage](#usage)
  - [CLI](#cli)
  - [API](#api)
  - [Python Library](#python-library)
- [Supported Document Formats](#supported-document-formats)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

This project provides an end-to-end pipeline for ingesting documents, extracting structured information, and producing high-quality summaries using large language models (LLMs) combined with traditional NLP techniques. It's designed to be modular, so you can plug in different models, storage backends, or document loaders as needed.

Typical use cases:
- Summarizing long reports or research papers into key takeaways
- Extracting entities, dates, and action items from contracts or emails
- Building searchable knowledge bases from unstructured document collections
- Batch-processing large document sets for downstream analytics

## Features

- **Multi-format ingestion** — PDF, DOCX, TXT, HTML, and Markdown support
- **Abstractive & extractive summarization** — choose the approach that fits your use case
- **Configurable summary length** — short highlights, paragraph summaries, or detailed briefs
- **Key information extraction** — entities, dates, topics, and action items
- **Batch processing** — analyze entire folders or document sets in one run
- **Pluggable LLM backends** — swap between providers/models via configuration
- **REST API** — integrate summarization into other applications
- **Caching layer** — avoid reprocessing unchanged documents

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌────────────────┐     ┌──────────────┐
│  Document   │ --> │   Parsing &  │ --> │  Analysis /     │ --> │  Summary /    │
│  Ingestion  │     │  Preprocessing│    │  LLM Pipeline   │     │  Output Store │
└─────────────┘     └──────────────┘     └────────────────┘     └──────────────┘
```

1. **Ingestion** — loads documents from local files, URLs, or cloud storage
2. **Preprocessing** — cleans text, splits into chunks, handles tokenization limits
3. **Analysis Pipeline** — runs summarization and extraction models
4. **Output** — returns structured results via CLI, API, or saved files

## Getting Started

### Prerequisites

- Python 3.10+
- pip or poetry
- An API key for your chosen LLM provider (e.g., `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`)
- (Optional) Docker, if running via container

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/ai-document-analysis-summarization.git
cd ai-document-analysis-summarization

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Copy the example environment file and fill in your credentials:

```bash
cp .env.example .env
```

```env
# .env
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=your_api_key_here
SUMMARY_LENGTH=medium
MAX_TOKENS=4096
LOG_LEVEL=INFO
```

## Usage

### CLI

```bash
# Summarize a single document
python main.py summarize --input path/to/document.pdf --output summary.txt

# Batch process a folder
python main.py batch --input-dir ./documents --output-dir ./summaries

# Extract key entities and action items
python main.py analyze --input path/to/document.pdf --extract entities,actions
```

### API

Start the API server:

```bash
uvicorn app.main:app --reload --port 8000
```

Example request:

```bash
curl -X POST http://localhost:8000/api/v1/summarize \
  -H "Content-Type: application/json" \
  -d '{
        "document_url": "https://example.com/report.pdf",
        "summary_length": "short"
      }'
```

Example response:

```json
{
  "summary": "The report outlines quarterly revenue growth of 12%...",
  "key_points": [
    "Revenue increased 12% YoY",
    "New product line launched in Q3",
    "Operating costs reduced by 8%"
  ],
  "entities": ["Q3 2025", "North America", "Product Line X"]
}
```

### Python Library

```python
from doc_analyzer import DocumentAnalyzer

analyzer = DocumentAnalyzer(provider="anthropic")

result = analyzer.summarize("path/to/document.pdf", length="medium")
print(result.summary)
print(result.key_points)
```

## Supported Document Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| PDF | `.pdf` | Text-based and scanned (via OCR) |
| Word | `.docx` | Full formatting-aware parsing |
| Plain Text | `.txt` | |
| HTML | `.html` | Strips markup, preserves structure |
| Markdown | `.md` | |

## Project Structure

```
ai-document-analysis-summarization/
├── app/                  # API application
├── doc_analyzer/         # Core library (parsing, analysis, summarization)
│   ├── loaders/
│   ├── pipelines/
│   └── models/
├── tests/                # Unit and integration tests
├── examples/              # Example scripts and notebooks
├── .env.example
├── requirements.txt
├── main.py               # CLI entry point
└── README.md
```

## Testing

```bash
pytest tests/ -v
```

## Roadmap

- [ ] Multi-language document support
- [ ] Fine-tuned domain-specific summarization models
- [ ] Web-based UI for uploads and review
- [ ] Support for additional storage backends (S3, GCS)
- [ ] Streaming summarization for very large documents

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

See `CONTRIBUTING.md` for detailed guidelines.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with modern LLM APIs for summarization and analysis
- Inspired by the need for faster, more accessible document review workflows
