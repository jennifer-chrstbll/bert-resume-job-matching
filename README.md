# BERT-Based Resume-Job Matching with ESCO Skill Normalization

## Overview

This project presents an NLP-based resume-job matching system that utilizes BERT embeddings and ESCO skill normalization to analyze candidate compatibility with job descriptions.

The system extracts skills from resumes and job postings, normalizes them into standardized ESCO taxonomy labels, and performs semantic similarity analysis to identify:

- Matching skills
- Missing competencies
- Skill gaps
- Overall resume-job compatibility
- Recommended certifications
- Recommended learning courses

Unlike traditional keyword-based recruitment systems, this project leverages transformer-based embeddings to understand contextual and semantic relationships between skills.

The project also includes an interactive demo application for real-time resume analysis and recommendation generation.

---

## Features

- Automated skill extraction
- Resume-job semantic matching
- BERT-based contextual embeddings
- ESCO skill normalization
- Skill gap analysis
- Resume compatibility scoring
- Certification recommendation system
- Course recommendation system
- NLP preprocessing pipeline
- Interactive demo application
- Explainable recommendation workflow

---

## Demo Application

Interactive demo application available here:

[NLP Demo Application](https://github.com/blubchi/NLP?utm_source=chatgpt.com)

### Demo Features

- Resume upload
- Job description analysis
- Real-time skill extraction
- Semantic matching
- Skill gap visualization
- Compatibility scoring
- ESCO standardized skill mapping
- Certification recommendations
- Course recommendations

---

## System Pipeline

![System Pipeline](images/system_pipeline.png)

### Workflow

```text
Resume & Job Description Input
                ↓
        Text Preprocessing
                ↓
      Skill Extraction (BERT)
                ↓
      ESCO Skill Normalization
                ↓
      Embedding Generation
                ↓
      Cosine Similarity Analysis
                ↓
     Resume-Job Matching Score
                ↓
        Skill Gap Analysis
                ↓
 Certification & Course Recommendation
```

---

## Technologies Used

### Natural Language Processing

- BERT
- Sentence Transformers
- NLP preprocessing
- Cosine Similarity

### Programming & Frameworks

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

### Visualization

- Matplotlib
- Seaborn

### Taxonomy & Standards

- ESCO Skills Taxonomy

### Demo Application

- Streamlit / Web-based Interface
- Interactive NLP dashboard
- Real-time analysis workflow

---

## Dataset

The project uses:

- Resume documents
- Job descriptions
- ESCO skill taxonomy database
- Certification datasets
- Online course metadata

### Input Formats

The system supports:
- PDF resumes
- Text-based resumes
- Job description documents
- Structured ESCO mappings

---

## NLP Preprocessing

The preprocessing pipeline includes:

- Lowercasing
- Tokenization
- Stopword removal
- Lemmatization
- Noise removal
- Skill phrase extraction

These preprocessing steps improve semantic understanding and matching consistency.

---

## Skill Extraction

### BERT-Based Embeddings

BERT embeddings are used to capture contextual semantic meaning from resume and job description text.

This enables:
- semantic skill matching
- synonym recognition
- contextual understanding
- reduced keyword dependency

instead of relying solely on exact keyword matching.

---

## ESCO Skill Normalization

Extracted skills are mapped into standardized ESCO taxonomy labels to ensure consistency between:

- resumes
- job descriptions
- occupation standards

This reduces ambiguity caused by:
- synonyms
- abbreviations
- inconsistent terminology

---

## Resume-Job Matching

The system calculates similarity between candidate skills and job requirements using:

- sentence embeddings
- cosine similarity scoring

### Matching Outputs

- Overall compatibility score
- Matched skills
- Missing skills
- Recommended improvements
- Skill gap analysis

---

## Certification & Course Recommendation System

Based on detected missing skills, the system generates personalized recommendations including:

### Certification Recommendations

- Industry-recognized certifications
- Role-specific certifications
- Technical competency pathways

### Course Recommendations

- Online learning resources
- Skill development courses
- Career-focused learning paths

The recommendation system helps users improve their qualifications and reduce identified skill gaps.

---

## Visualizations

### BERT Architecture

![BERT Architecture](images/bert_architecture.png)

### ESCO Mapping Workflow

![ESCO Mapping](images/esco_mapping.png)

### Cosine Similarity Analysis

![Cosine Similarity](images/cosine_similarity.png)

### Skill Gap Analysis

![Skill Gap Analysis](images/skill_gap_analysis.png)

### Recommendation Dashboard

![Dashboard Preview](images/dashboard_preview.png)

---

## Key Findings

- BERT embeddings significantly improve semantic skill matching.
- ESCO normalization reduces inconsistencies between resumes and job descriptions.
- Semantic similarity outperforms traditional keyword-based matching approaches.
- Skill gap analysis provides interpretable recommendations for candidates.
- Personalized certification and course recommendations improve practical usability for career development workflows.

---

## Interactive Demo

The deployed application demonstrates:

- Real-time resume processing
- Automated job matching
- NLP-powered semantic analysis
- Skill recommendation generation
- Certification recommendation
- Course recommendation
- Resume compatibility evaluation

Demo repository:

[Interactive Demo Repository](https://github.com/blubchi/NLP?utm_source=chatgpt.com)

---

## Google Colab Notebook

### Notebook
[Open Notebook](https://colab.research.google.com/drive/1VIMdpXrzpmLkUyM1xflq0xwWqliojVS-?usp=sharing)

---

## Research Paper

[Read Full Paper](paper/paper.pdf)

---

## Repository Structure

```text
bert-resume-job-matching/
│
├── README.md
├── LICENSE
│
├── notebooks/
│   └── resume_job_matching_pipeline.ipynb
│
├── images/
│   ├── system_pipeline.png
│   ├── bert_architecture.png
│   ├── preprocessing_pipeline.png
│   ├── cosine_similarity.png
│   ├── skill_gap_analysis.png
│   ├── esco_mapping.png
│   └── dashboard_preview.png
│
├── data/
│   ├── sample_resume.pdf
│   ├── sample_job_description.txt
│   ├── esco_subset.csv
│   └── certification_dataset.csv
│
└── paper/
    └── paper.pdf
```

---

## Future Improvements

- Add multilingual resume support
- Deploy production-ready web application
- Integrate LinkedIn job scraping
- Add real-time labor market analytics
- Fine-tune BERT models on recruitment datasets
- Add recruiter analytics dashboard
- Integrate vector databases for large-scale retrieval
- Add personalized learning roadmap generation

---

## Potential Applications

- HR recruitment systems
- Automated applicant screening
- Resume optimization platforms
- Career recommendation systems
- Talent analytics dashboards
- Enterprise hiring pipelines
- Professional upskilling platforms

---

## Authors

Natural Language Processing Research Project  
Universitas Pelita Harapan