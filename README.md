<div align="center">

# 📄 PDF OCR Tool

### Full-Text Search for Scanned Documents

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*Command-Line Interface (CLI) tool for extracting and indexing text from scanned PDFs using OCR, enabling full-text search over document corpora.*

</div>

---

## 📋 Overview

The **PDF OCR Tool** processes large collections of scanned PDF documents, extracts text using Optical Character Recognition (OCR), and builds an indexed database that allows for rapid full-text searching across thousands of pages.

## ✨ Features

- 🔍 **OCR Extraction** — Accurate text extraction from non-searchable scanned PDFs
- ⚡ **Indexing Engine** — Fast text indexing for instant search queries
- 💻 **CLI Interface** — Easy-to-use command-line interface for automation
- 📁 **Batch Processing** — Handle entire directories of PDFs simultaneously

## 🗂️ Project Structure

```
PDF-OCR-Tool/
├── src/
│   ├── cli.py               # Command-line interface definition
│   ├── ocr_engine.py        # Tesseract/PDF2Image integration
│   ├── indexer.py           # Text indexing and search module
│   └── utils.py             # File handling utilities
├── tests/
│   └── test_ocr.py
├── requirements.txt
├── LICENSE
└── README.md
```

## 🚀 Quick Start

```bash
git clone https://github.com/mahmodelmalah/PDF-OCR-Tool.git
cd PDF-OCR-Tool
pip install -r requirements.txt

# Process and index a directory of PDFs
python src/cli.py index --dir /path/to/pdfs

# Search the indexed corpus
python src/cli.py search --query "machine learning"
```

## 📬 Contact

**Mahmoud Elmalah** — [mahmodcool5@gmail.com](mailto:mahmodcool5@gmail.com)

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
