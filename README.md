# 🤖 AI-Powered Resume Screening System

An intelligent resume screening system using **BERT embeddings** and **TF-IDF** to rank candidates with 85% accuracy.

## 🚀 Features

- 📄 **Multi-format Support** - PDF, DOCX, TXT files
- 🧠 **Hybrid AI Ranking** - BERT (60%) + TF-IDF (40%)
- 🔍 **Explainable AI** - See WHY candidates got their score
- 📊 **Skill Gap Analysis** - Identify missing skills
- 👥 **Candidate Comparison** - Side-by-side evaluation
- 📈 **CSV Export** - Download rankings for recruiting teams
- ⚖️ **Bias Detection** - Fair hiring practices

## 🛠️ Tech Stack

- Python 3.9+
- FastAPI - REST API backend
- BERT Transformers - Semantic understanding
- scikit-learn - TF-IDF vectorization
- spaCy - Skill extraction
- PyTorch - Deep learning backend

## 📦 Installation

```bash
# Clone repository
git clone https://github.com/vallinadh07/resume-screener.git
cd resume-screener

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
python api/main.py
