<p><small>Best View in <a href="https://github.com/settings/appearance">Light Mode</a> and Desktop Site</small></p><br/>

# AI Resume Analyzer & Job Fit Scorer

A system that analyzes resumes and evaluates their fit for specific job roles using NLP and a modular scoring architecture.

---

## Overview

This project builds an AI-powered Resume Analyzer that:

- Extracts structured data from resumes using NLP  
- Matches resumes against job descriptions  
- Computes a **Job Fit Score**  
- Suggests targeted improvements for freshers  

---

## Problem Statement

Freshers often apply to multiple roles with generic resumes, leading to low selection rates.

This system addresses that by:

- Evaluating resume relevance per role  
- Providing actionable feedback  
- Enabling iterative resume improvement  

---

## Architecture Focus

### NLP Module
- Resume parsing (PDF/Text)  
- Entity extraction (skills, education, experience)  
- Keyword normalization and clustering  

### Strategy Pattern
- Role-based scoring strategies (e.g., Backend, Frontend, ML)  
- Dynamic switching of evaluation logic  
- Extensible for new job roles  

---

## Features

### Resume Analysis
- Extract key sections and metadata  
- Identify missing or weak sections  

### Job Fit Scoring
- Match resume with job description  
- Compute relevance score  
- Highlight gaps  

### Recommendations
- Skills to add  
- Projects to include  
- Resume improvements  

### Analytics
- Resume score breakdown  
- Role-wise performance  
- Keyword match insights  

---

## Tech Stack

### Frontend
- Streamlit / Web UI  

### Backend
- Python  

### Database
- MySQL  

### NLP & Processing
- spaCy / NLTK  
- pdfminer / pyresparser  
- pandas  

---

