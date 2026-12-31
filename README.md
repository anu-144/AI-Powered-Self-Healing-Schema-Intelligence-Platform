# AI-Powered Self-Healing Schema Intelligence Platform

# 🧠 Enterprise AI-Powered Schema Healing System

An intelligent, multi-stage, resilient data engineering pipeline designed to automatically detect and repair schema drift between incoming raw data and expected target schemas. Built with Streamlit, Python, RapidFuzz, and Ollama (local LLM).

---

## 🚀 The Business Problem & Solution

In modern data platform engineering, downstream systems (pipelines, warehouses, ML models) demand exact schema conformity. In production, schemas drift constantly due to:

- Abbreviations (`diag` vs `diagnosis`, `avg_rad` vs `radius mean`)
- Typos (`diagnsis` vs `diagnosis`)
- Naming Conventions (camelCase, snake_case, spaces, hyphens)
- Semantics/Synonyms (`id` / `patient_identifier` vs `person_id`)
- Jumbled Column Order

Traditional approaches use simple exact string matching, which breaks on any drift and stalls pipelines. Running all columns through an LLM introduces unacceptable latency and cost.

### Our Hybrid Solution

This system uses a 4-stage progressive matching pipeline. It resolves simple mismatches deterministically in milliseconds, isolating only the most ambiguous columns for Local LLM semantic matching.

---

## 🏗️ Architecture & Processing Pipeline

```text
                                  +-----------------------+
                                  |   Incoming Data CSV   |
                                  +-----------+-----------+
                                              |
                                              v
                                  +-------------------------------+
                                  |    Stage 1: Exact Matching    | (Instant)
                                  +-------------------------------+
                                              | (unmatched)
                                              v
                                  +-------------------------------+
                                  |  Stage 2: Normalized Matching | (Instant)
                                  +-------------------------------+
                                              | (unmatched)
                                              v
                                  +-------------------------------+
                                  |    Stage 3: Fuzzy Matching    | (RapidFuzz)
                                  +-------------------------------+
                                              | (unmatched)
                                              v
                                  +-------------------------------+
                                  |   Stage 4: Semantic AI Match  | (Local LLM; Phi-3 via Ollama)
                                  +-------------------------------+
                                              |
                                              v
                                  +-------------------------------+
                                  |    Post-Mapping Validation    | (Duplicate & missing checks)
                                  +-------------------------------+
                                              |
                                              v
                                  +-------------------------------+
                                  |     Schema Reconstruction     | (Reorder, cast, pad missing)
                                  +-------------------------------+
```

### 1. Progressive Matching Stages

1. Stage 1 - Exact String Matching: Fast, direct mapping.
2. Stage 2 - Case & Delimiter Normalization: Lowercases, strips punctuation, and normalizes spaces, hyphens, and underscores.
3. Stage 3 - Token-based Fuzzy Matching: Uses `RapidFuzz` to catch typos, abbreviations and similar column names.
4. Stage 4 - Semantic AI Matching: Unresolved columns are sent to a local LLM with structural constraints to identify semantically related columns.

### 2. Validation & Security Layer

- Missing Column Analysis: Flags expected columns that could not be matched.
- Duplicate Mapping Prevention: Prevents multiple incoming columns from mapping to the same expected column.
- Extra Column Detection: Flags unexpected incoming columns.
- Schema Reconstruction: Reorders columns and handles missing expected columns.

---

## 🛠️ Code Structure

```text
AI-Powered-Self-Healing-Schema-Intelligence-Platform/
├── app.py                 # Streamlit frontend
├── schema_healer.py       # Schema healing and Ollama integration
├── matcher.py             # Multi-stage schema matching logic
├── validator.py           # Schema validation
├── utils.py               # Data normalization and utility functions
├── logger.py              # Logging functionality
├── config.py              # Configuration settings
├── requirements.txt       # Python dependencies
├── .gitignore              # Git ignore configuration
├── sample_expected_schema.csv
├── sample_incoming_data.csv
└── media/                  # Project media and visual assets
```

---

## 🎨 Enterprise UI Theme (Black & Gold)

The Streamlit interface uses a custom Black & Gold visual theme.

- Background: Dark charcoal and black shades.
- Primary Accents: Gold highlights.
- Sub-accents: White text and contrasting interface elements.
- Features: Interactive schema matching interface, file upload, matching results and validation information.

---

## 🚦 How to Setup & Run

### Prerequisites

- Python 3.9+
- Ollama installed locally

### Setup

1. Clone this repository:

```bash
git clone https://github.com/anu-144/AI-Powered-Self-Healing-Schema-Intelligence-Platform.git
cd AI-Powered-Self-Healing-Schema-Intelligence-Platform
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Ollama and download the model:

```bash
ollama run phi3
```

4. Launch the application:

```bash
streamlit run app.py
```

---

## 📸 Output & Demonstrations

### 1. Upload & Preview

Upload the test files (`sample_expected_schema.csv` and `sample_incoming_data.csv`).

### 2. Strategy Metrics & Mappings

Click Run Schema Healing to execute the matching process and review the matching strategies.

### 3. Downloads

Review and download the generated schema mapping and validation outputs, if available in the application.

### 4. Output Demo

View the schema matching results, validation information and reconstructed dataset through the application interface.
### 🎥 Project Demonstration Video

[▶ Watch the AI-Powered Self-Healing Schema Intelligence Platform Demo](Media/output.mp4)
