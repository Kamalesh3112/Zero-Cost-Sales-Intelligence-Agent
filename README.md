# Sales-Intelligence-Agent
ZohoAgent AI is the first sales intelligence system that is truly at no cost built on the Zoho CRM ecosystem for Indian SMEs. Most sales intelligence systems "intelligently" utilize expensive LLM APIs (GPT-4, Claude) that cost ₹50,000-5,00,000/month. This prototype shows that at least 85% sales intelligence is possible using just simple rule.

# ZohoAgent AI - Zero-Cost Sales Intelligence

**Enterprise-Grade Sales Intelligence for Indian SMEs—Without the Enterprise Price Tag**

[![Demo](https://img.shields.io/badge/Demo-Google%20Colab-orange)](YOUR_COLAB_LINK_HERE)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green)](https://fastapi.tiangolo.com/)

---

## Tech Stack

| Area | Technology |
|------|------------|
| **Runtime** | Python 3.10+ |
| **Development Environment** | Google Colab / Jupyter Notebook |
| **API Framework** | FastAPI |
| **ASGI Server** | Uvicorn |
| **Data Models** | Pydantic |
| **Database** | SQLite |
| **HTTP Client** | Requests |
| **CRM Integration** | Zoho CRM REST API connector with OAuth configuration support |
| **Sales Intelligence** | Custom rule-based lead scoring and risk-assessment engine |
| **Demo Data** | Representative mock SME leads (no external API keys required) |

The prototype runs as a FastAPI service inside the notebook. It exposes health, lead-fetching, analysis, and cost-report endpoints, stores analysis history in SQLite, and uses a demo Zoho CRM connector backed by mock lead data. The Zoho OAuth fields are placeholders in demo mode and can be replaced for a live CRM integration.

---

## What Problem Does This Solve?

**The Challenge:**

Indian SMEs (50-500 employees) using Zoho CRM face an impossible choice:

- **Big Consulting Firms** (Accenture/Deloitte): ₹50L-₹4Cr per project, 6-12 months implementation
- **Build In-House**: ₹20-40L/year per AI engineer, 12-24 months to production
- **Sales Automation SaaS**: ₹2,000-10,000/month with expensive LLM API costs
- **Status Quo**: Manual processes losing 30-40% sales productivity

**The Solution:**

ZohoAgent AI delivers **80-85% of sales intelligence functionality at 2% of the cost** using smart rule-based algorithms instead of expensive LLM APIs.

---

## Key Features

### **Lead Scoring (0-100)**
Analyzes leads across 7+ dimensions:
- Lead source quality (Referral=50pts, Website=40pts, Cold Call=20pts)
- Industry fit (SaaS/Finance=15pts, Tech=10pts)
- Company size (SME sweet spot: 50-200 employees)
- Data completeness (Email + Phone + Company)
- Revenue potential, engagement signals

### **Risk Assessment**
Automatically flags:
- Stale leads (>90 days no activity)
- Missing critical contact information
- Low engagement scores (<40)

### **Actionable Insights**
Generates human-readable observations:
- "Excellent lead quality (score: 85/100)"
- "High-value source: Referral"
- "Perfect fit: 120 employees (SME sweet spot)"

### **Recommended Actions**
Specific next steps with owner assignments:
- "PRIORITY: Immediate outreach - high conversion probability"
- "Schedule follow-up call within 48 hours"
- "Add to nurture campaign"

---

## Cost Comparison

**Monthly Cost (10,000 lead analyses):**

| Solution | Monthly Cost |
|----------|-------------|
| **ZohoAgent AI (Rule-Based)** | **₹0** |
| GPT-3.5 API | ₹3,000-5,000 |
| GPT-4 API | ₹50,000-80,000 |
| Clearbit Enrichment | ₹4,15,000 |

**Result: 28-100x cost advantage**

---


**Total Ongoing Cost: ₹0**

---

## Quick Start (3 Minutes)

### **Option 1: Google Colab (Easiest - No Setup Required)**

1. **Open the Demo:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]([YOUR_COLAB_LINK_HERE](https://colab.research.google.com/drive/1YsFPNn-wAHcbuhQVYSFSmA4ykrKZYzRj?usp=sharing))

2. **Run All Cells:** `Runtime → Run all`

3. **View Results:** Scroll to bottom for complete analysis of 10 sample leads

**That's it!** The demo runs with mock data—no API keys required.

---

### **Option 2: Local Installation**

#### Prerequisites
- Python 3.10+
- pip

#### Installation

## Quick Start (3 Minutes)

### **Option 1: Google Colab (Easiest - No Setup Required)**

1. **Open the Demo:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_COLAB_LINK_HERE)

2. **Run All Cells:** `Runtime → Run all`

3. **View Results:** Scroll to bottom for complete analysis of 10 sample leads

**That's it!** The demo runs with mock data—no API keys required.

---

### **Option 2: Local Installation**

#### Prerequisites
- Python 3.10+
- pip

 - **Run:** !pip install -q fastapi uvicorn pyngrok httpx python-dotenv pydantic

