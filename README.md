# ☀️ Solar PV Analyzer — Thailand

> **Internship Project** — Data Science Intern (Apprentice Program) at **KBTG (K-LAB)** · July – December 2024

Developed a deep learning system using **PyTorch** and **Satellite Imagery Analysis** to calculate roof surface area and predict solar energy potential at any location in Thailand.

[![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-latest-EE4C2C?logo=pytorch)](https://pytorch.org)
[![Flask](https://img.shields.io/badge/Flask-latest-lightgrey?logo=flask)](https://flask.palletsprojects.com)
[![LangChain](https://img.shields.io/badge/LangChain-latest-green)](https://langchain.com)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 🏦 Background

During my internship at **KBTG K-LAB** (the innovation and technology lab of Kasikorn Bank), I developed a solar energy optimization tool that combines geospatial analysis with computer vision. The system helps users assess the viability of rooftop solar installation by automatically calculating usable roof area from satellite imagery and overlaying it with Thailand-wide solar irradiance data.

The tool also includes a Thai-language AI assistant powered by a Retrieval-Augmented Generation (RAG) pipeline to answer questions about solar panel sizing, costs, and government incentives.

---

## 🌟 Features

| Feature | Technology |
|---------|-----------|
| 🗺️ Interactive satellite map | Leaflet.js + Google Satellite tiles |
| ☀️ Solar irradiance lookup | Global Solar Atlas GeoTIFF + Rasterio |
| 🏠 AI roof segmentation | Segment Anything Model (SAMGeo) via PyTorch |
| 💰 ROI / savings calculator | Custom financial model |
| 🤖 Thai-language AI chatbot | Groq LLM (Llama 3.1 70B) + RAG (LangChain + ChromaDB) |
| 📍 Location search | Nominatim geocoding |

---

## 🏗️ System Architecture

```
Browser (Leaflet.js)
       │
       │  Click on map → lat/lon
       ▼
Flask Backend
    ├── GET  /                     → Serve interactive map UI
    ├── POST /get_data             → Read solar GeoTIFF at coordinates
    ├── POST /perform_segmentation → SAMGeo roof area detection (PyTorch)
    ├── POST /get_rag_response     → Groq LLM + ChromaDB RAG chatbot
    └── POST /search_location      → Nominatim geocoding
         │
         ├── GeoTIFF files  (GHI, DNI, DIF, GTI, PVOUT, OPTA, TEMP)
         ├── SAM ViT-H checkpoint  (sam_vit_h_4b8939.pth)
         └── Knowledge base (solar_info/a.txt)
```

---

## ☀️ Solar Data Layers

Data sourced from [Global Solar Atlas v2](https://globalsolaratlas.info) — Thailand coverage.

| File | Metric | Unit |
|------|--------|------|
| `GHI.tif` | Global Horizontal Irradiance | kWh/m²/day |
| `DNI.tif` | Direct Normal Irradiance | kWh/m²/day |
| `DIF.tif` | Diffuse Horizontal Irradiance | kWh/m²/day |
| `GTI.tif` | Global Tilted Irradiance | kWh/m²/day |
| `PVOUT.tif` | PV Power Output | kWh/kWp/day |
| `OPTA.tif` | Optimal Panel Tilt Angle | degrees |
| `TEMP.tif` | Air Temperature | °C |

Monthly PVOUT layers (`PVOUT_01.tif` – `PVOUT_12.tif`) are also included for seasonal analysis.

---

## 🏠 Roof Segmentation (PyTorch + SAM)

The segmentation pipeline uses **Segment Anything Model (ViT-H)** via the `segment-geospatial` library:

1. Download high-resolution satellite tile at zoom level 20 for the clicked location
2. Run SAM inference to generate roof polygon masks
3. Convert masks to vector format (GeoJSON / Shapefile)
4. Calculate total usable roof area in m²

The roof area feeds directly into the ROI calculator for solar panel sizing recommendations.

---

## 🤖 Thai-Language RAG Chatbot

```python
# Knowledge base: solar_info/a.txt (Thai solar PV information)
# Pipeline:
#   1. Chunk text at 1,000 characters
#   2. Embed with HuggingFace sentence-transformers
#   3. Store in ChromaDB vector store
#   4. At query time: retrieve relevant chunks → Groq Llama 3.1 70B → Thai response

chat_model = ChatGroq(model_name="llama-3.1-70b-versatile")
```

**Knowledge base covers:**
- Solar panel sizes (100W – 1,000W+) and installation area requirements
- 2024 pricing guide: ฿50,000 – ฿500,000+ depending on system size
- Typical payback period: 5–8 years
- Expected ROI: ~10–15% per year
- Panel lifespan: 25–30 years (inverter: 10–15 years)
- Thai government incentives: Solar Rooftop program, BOI promotion

To update the knowledge base, edit `solar_info/a.txt` and restart the server.

---

## 🚀 Quick Start

### Prerequisites

```bash
pip install -r requirements.txt
```

**Download the SAM model checkpoint** (not included — 632 MB):
```bash
mkdir -p model
wget https://dl.fbaipublicfiles.com/segment_anything/sam_vit_h_4b8939.pth -P model/
```

**Set environment variables:**
```bash
export GROQ_API_KEY=your_groq_api_key_here
```

### Running on Google Colab (recommended — GPU required for fast segmentation)

```python
# Set your credentials in the notebook:
NGROK_TOKEN  = "your_ngrok_token"
GROQ_API_KEY = "your_groq_api_key"

# Run all cells — the app prints a public ngrok URL
```

### Running locally

```bash
# GPU strongly recommended for SAM inference
jupyter notebook solar_pv_app.ipynb
```

---

## 📁 Project Structure

```
solar-pv-analyzer/
├── solar_pv_app.ipynb              # Main application (Flask + frontend)
├── requirements.txt
├── solar_info/
│   └── a.txt                       # Thai-language solar knowledge base
├── data/
│   ├── Thailand_GISdata_LTAy_.../  # GeoTIFF daily average solar data
│   └── Thailand_GISdata_LTAy_.../  # GeoTIFF yearly/monthly totals
└── model/
    └── sam_vit_h_4b8939.pth        # SAM checkpoint (download separately)
```

---

## 💡 ROI Calculator

The built-in financial calculator accepts:

| Input | Source |
|-------|--------|
| Roof area (m²) | Auto-filled from SAM segmentation |
| Daily peak sun hours | Auto-filled from GHI/PVOUT data at clicked location |
| Electricity price (฿/unit) | User input |
| System installation cost (฿) | User input |

**Output:** Monthly savings estimate, payback period, 25-year net benefit.

---

## ⚠️ Known Limitations

| Limitation | Status |
|-----------|--------|
| No land parcel data (DOL) | SAM segments the full satellite image; planned integration with Thailand's Department of Land API to mask non-relevant areas |
| Colab-only deployment | Uses ngrok tunneling; planned migration to dedicated cloud hosting |
| Static knowledge base | Requires manual update + server restart for new solar pricing/policy data |
| SAM model not in repo | Must download separately (~632 MB) |

---

## 🔭 Next Steps

- [ ] Integrate Thailand DOL API for land parcel boundary masking before SAM inference
- [ ] Add web-based shapefile viewer for interactive segmentation result visualization
- [ ] Real-time electricity tariff data from PEA / MEA APIs
- [ ] Batch analysis mode for multiple locations
- [ ] Migrate from Colab + ngrok to dedicated cloud deployment

---

## 📦 Key Dependencies

```
flask, pyngrok              — Web server and public tunnel
rasterio, geopandas         — GeoTIFF raster and vector processing
segment-geospatial, torch   — SAMGeo roof segmentation (PyTorch)
langchain, langchain-groq   — LLM orchestration
sentence-transformers       — Text embeddings for RAG
chromadb                    — Vector store
folium, leafmap             — Map visualization
```

---

## 👤 Author

**Data Science Intern — KBTG K-LAB Apprentice Program**
July 2024 – December 2024

*Built as part of the Solar Energy Optimization initiative at KBTG (Kasikorn Business-Technology Group).*
