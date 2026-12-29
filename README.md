# Talent Intelligence Platform

A resume intelligence application that transforms unstructured PDF and Word documents into structured candidate profiles, enabling users to search, filter, and explore professional experience through an interactive Streamlit interface.

## Project Overview

The Talent Intelligence Platform combines document processing, local large language models (LLMs), structured data validation, and interactive visualization to make candidate information easier to explore.

The project is designed around two complementary components:

- **Resume Processing Pipeline:** Extracts information from PDF and DOCX resumes, converts it into structured JSON records, standardizes employment dates, estimates professional experience, and classifies industry exposure.
- **Streamlit Application:** Loads the processed candidate profiles and provides an interface for searching, filtering, reviewing, and analyzing the resulting data.

Separating resume processing from the application allows candidate records to be prepared independently and reused without rerunning LLM extraction every time a user interacts with the platform.

## Key Features

### Resume Processing
- Extracts text from PDF and DOCX documents.
- Uses a locally hosted LLM through Ollama to extract structured candidate information.
- Organizes extracted information into a consistent JSON schema.
- Normalizes employment dates and calculates approximate professional experience.
- Classifies industry exposure based on resume content.
- Validates structured records before they are used by the application.

### Candidate Search and Exploration
- Search and filter candidate profiles using multiple professional criteria.
- Explore candidate experience, skills, industries, and other qualifications.
- Review individual candidate profiles alongside their original resumes.
- Visualize distributions and patterns across the candidate population.
- Export filtered candidate results to CSV.

## Project Workflow

1. **Resume ingestion:** Read PDF and DOCX documents from the source directory.
2. **Text extraction:** Extract document text for downstream processing.
3. **LLM-based parsing:** Convert unstructured resume content into structured candidate records.
4. **Data standardization:** Normalize employment dates, calculate experience, and classify industry exposure.
5. **Validation:** Review the resulting records for completeness and consistency.
6. **Data persistence:** Save processed candidate information as JSON.
7. **Application:** Load the structured records into Streamlit for candidate search, exploration, and analytics.

## Technology Stack

- **Python** — Data processing and application development
- **Ollama / Llama 3.2** — Local LLM-based resume extraction and classification
- **Pandas** — Data manipulation and analysis
- **Streamlit** — Interactive application
- **Plotly** — Data visualization
- **PyPDF** — PDF text extraction
- **python-docx** — Word document processing
- **Jupyter Notebook** — Data pipeline development and documentation

## Repository Structure

```text
talent_intelligence_platform/
│
├── app.py
├── talent_intelligence_platform.ipynb
├── requirements.txt
│
└── resumes/
    ├── [source resume documents]
    └── [processed candidate JSON files]
```

*The exact contents of the `resumes/` directory depend on the dataset included with the project.*

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/irfrank73/talent_intelligence_platform.git
cd talent_intelligence_platform
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Ollama

Install Ollama and download the model used by the processing pipeline:

```bash
ollama pull llama3.2
```

Make sure the Ollama service is running before executing the LLM-based notebook sections.

### 5. Run the Resume Processing Pipeline

Open `talent_intelligence_platform.ipynb` and execute the relevant cells from the project root.

Place source PDF and DOCX documents in the `resumes/` directory. The notebook processes the documents and generates structured candidate data for the application.

Previously processed results can be reused rather than rerunning extraction, depending on the pipeline configuration.

### 6. Launch the Streamlit Application

Once the processed candidate JSON file is available, launch the application from the project root:

```bash
streamlit run app.py
```

The application will open in your browser.

## Future Development

Potential enhancements include:

- Semantic candidate search using embeddings.
- Natural-language search alongside structured filters.
- Candidate relevance scoring and ranking.
- Field-level extraction confidence and improved validation.
- Automated resume ingestion and incremental data updates.
- Persistent database storage and expanded analytics.
- Processing monitoring, logging, and data access controls.

## Notes

This project is a prototype intended to demonstrate document processing, LLM-assisted information extraction, data standardization, and interactive candidate exploration.

LLM-extracted information should be treated as provisional and reviewed against the original source documents before being used in consequential decisions.

