# ☀️ Solar PV Analyzer — Thailand

> An interactive web application for analyzing rooftop solar photovoltaic potential at any location in Thailand, combining GIS solar data, AI-powered roof segmentation, and a Thai-language RAG chatbot.

[![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-latest-lightgrey?logo=flask)](https://flask.palletsprojects.com)
[![LangChain](https://img.shields.io/badge/LangChain-latest-green)](https://langchain.com)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 🌟 Features

| Feature | Technology |
|---------|-----------|
| 🗺️ Interactive map | Leaflet.js + Google Satellite |
| ☀️ Solar irradiance data | Global Solar Atlas GeoTIFF + Rasterio |
| 🏠 Roof segmentation | Segment Anything Model (SAMGeo) |
| 💰 ROI calculator | Custom financial model |
| 🤖 Thai-language chatbot | Groq LLM (Llama 3.1 70B) + RAG |
| 📍 Location search | Nominatim geocoding |

---

## 🏗️ System Architecture

```
Browser (Leaflet.js)
    │
    │  Click on map → lat/lon
    │
    ▼
Flask Backend
    ├── GET  /                    → Serve map UI
    ├── POST /get_data            → Read solar GeoTIFF at coordinates
    ├── POST /perform_segmentation→ SAMGeo roof area detection
    ├── POST /get_rag_response    → Groq LLM + ChromaDB RAG chatbot
    └── POST /search_location     → Nominatim geocoding
         │
         ├── GeoTIFF files (GHI, DNI, DIF, GTI, PVOUT, OPTA, TEMP)
         ├── SAM ViT-H checkpoint (sam_vit_h_4b8939.pth)
         └── Knowledge base (solar_info/a.txt)
```

---

## ☀️ Solar Data Layers

| File | Metric | Unit |
|------|--------|------|
| `GHI.tif` | Global Horizontal Irradiance | kWh/m²/day |
| `DNI.tif` | Direct Normal Irradiance | kWh/m²/day |
| `DIF.tif` | Diffuse Horizontal Irradiance | kWh/m²/day |
| `GTI.tif` | Global Tilted Irradiance | kWh/m²/day |
| `PVOUT.tif` | PV Power Output | kWh/kWp/day |
| `OPTA.tif` | Optimal Panel Tilt Angle | degrees |
| `TEMP.tif` | Air Temperature | °C |

Source: [Global Solar Atlas v2](https://globalsolaratlas.info) — Thailand coverage

---

## 🤖 RAG Chatbot

The chatbot answers solar PV questions **in Thai** using Retrieval-Augmented Generation:

```python
# Knowledge base: solar_info/a.txt
# Chunked at 1,000 characters → embedded with HuggingFace → stored in ChromaDB
# At query time: retrieve relevant chunks → Groq Llama 3.1 70B generates Thai response

chat_model = ChatGroq(model_name="llama-3.1-70b-versatile")
```

**Knowledge base covers:**
- Solar panel sizes (100W – 1,000W+) and installation area requirements
- 2024 pricing: ฿50,000 – ฿500,000+ depending on system size
- Payback period: 5–8 years
- ROI: ~10–15% per year
- Panel lifespan: 25–30 years
- Thai government incentives (Solar Rooftop program, BOI)

To update the knowledge base, edit `solar_info/a.txt` and restart the server.

---

## 🚀 Quick Start

### Prerequisites

```bash
pip install -r requirements.txt
```

**Download the SAM model checkpoint** (not included — 632 MB):
```bash
wget https://dl.fbaipublicfiles.com/segment_anything/sam_vit_h_4b8939.pth -P model/
```

**Set environment variables:**
```bash
export GROQ_API_KEY=your_groq_api_key_here
```

### Running on Google Colab (recommended for SAM GPU)

```python
# In the notebook, set your tokens:
NGROK_TOKEN = "your_ngrok_token"
GROQ_API_KEY = "your_groq_api_key"

# Then run all cells — the app will print a public ngrok URL
```

### Running locally

```bash
# Requires GPU for fast segmentation (CPU works but is slow)
jupyter notebook solar_pv_app.ipynb
# or extract the Flask app cells and run: python app.py
```

---

## 📁 Project Structure

```
solar-pv-analyzer/
├── solar_pv_app.ipynb          # Main application (Flask + frontend)
├── requirements.txt
├── solar_info/
│   └── a.txt                   # Thai-language knowledge base
├── data/
│   ├── Thailand_GISdata_.../   # GeoTIFF solar data files
│   └── ...
└── model/
    └── sam_vit_h_4b8939.pth    # SAM checkpoint (download separately)
```

---

## 💡 ROI Calculator Inputs

The frontend financial calculator accepts:

| Input | Description |
|-------|-------------|
| Roof area (m²) | From segmentation or manual entry |
| Electricity price (฿/unit) | Current tariff |
| System cost (฿) | Installation quote |
| Daily sun hours | Pre-filled from GHI data |

**Output:** Monthly savings, payback period, 25-year net benefit.

---

## ⚠️ Known Limitations

| Limitation | Status |
|-----------|--------|
| No land boundary data (DOL) | Segmentation processes full satellite image; planned integration with Thailand Department of Land API |
| Colab-dependent deployment | ngrok tunneling; planned migration to dedicated hosting |
| Static knowledge base | No real-time price/policy updates; requires manual refresh |
| SAM model not included | Must download separately (~632 MB) |

---

## 🔭 Next Steps

- [ ] Integrate Thailand DOL API for land parcel masking before segmentation
- [ ] Add web-based shapefile viewer for segmentation results
- [ ] Real-time electricity price data from PEA/MEA APIs
- [ ] Multi-location batch analysis
- [ ] Migrate from Colab to dedicated cloud hosting

---

## 📦 Key Dependencies

```
flask, pyngrok          — Web server and tunnel
rasterio, geopandas     — GeoTIFF and vector data processing
segment-geospatial      — SAMGeo roof segmentation
langchain, langchain-groq — LLM orchestration
sentence-transformers   — Text embeddings for RAG
chromadb                — Vector store
folium, leafmap         — Map visualization
```

---

*Built as a POC for solar potential analysis and rooftop area estimation in Thailand.*
