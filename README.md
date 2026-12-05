# 🏨 Hotel Booking Analytics & RAG

<p align="center">
  <img src="images/dashboard_preview.png" alt="Hotel Booking Analytics dashboard preview" width="840">
</p>

A local, full-stack analytics and question-answering application for hotel booking data. It combines an interactive **Streamlit** dashboard, a **FastAPI** backend, **PostgreSQL** storage, and a **retrieval-augmented generation (RAG)** pipeline built on **FAISS** and **Ollama** — so you can explore booking trends visually *and* ask natural-language questions about the data, all running locally with no external AI APIs.

> **Project status:** local prototype / proof of concept. See the [Product and Engineering Roadmap](ROADMAP.md) for planned improvements and future releases.

---

## ✨ Features

- **📊 Analytics dashboard** — seven interactive Plotly charts: revenue trends, cancellation rate, top booking countries, monthly booking volume, lead-time trends, ADR (average daily rate) distribution, and stay duration.
- **💬 Natural-language Q&A** — ask questions like *"What is the average lead time for the City Hotel?"* and get answers grounded in the actual booking data via the RAG pipeline.
- **🧠 Conversation memory** — the assistant remembers earlier turns, so follow-up questions work naturally.
- **🛠️ Synthetic data generation** — insert randomly generated booking records through the UI or API to see the analytics and insights update.
- **❤️ Health checks** — one endpoint reports the state of the database, vector store, and QA chain.
- **🗂️ Data pipeline** — Jupyter notebooks in `data_cleaning/` document the cleaning and schema-design steps from the raw dataset.

---

## 🧱 Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | Streamlit, Plotly | Dashboard UI, chart rendering, chat interface |
| **Backend** | FastAPI, Uvicorn | REST API, CORS, routing |
| **Database** | PostgreSQL (psycopg2, SQLAlchemy) | Booking-record storage, LISTEN/NOTIFY events |
| **Data processing** | Pandas | Aggregations, insight generation |
| **RAG / AI** | LangChain, FAISS (faiss-cpu), Ollama | Embeddings (`nomic-embed-text`), LLM generation (`phi4`), vector search |
| **Language** | Python 3.10+ | Single language across the stack |

---

## 🏗️ Architecture

<p align="center">
  <img src="images/hotel_booking_architecture.png" alt="System architecture diagram" width="840">
</p>

1. The **Streamlit UI** sends HTTP/JSON requests to the FastAPI service at `http://localhost:8000/api`.
2. The API reads and writes booking records in the PostgreSQL `hotel_bookings` table.
3. On startup, the backend generates textual insights from the data, embeds them with Ollama, stores them in a **FAISS** vector index, and builds the RAG question-answering chain.
4. The frontend renders the API's Plotly charts and chat responses.

<details>
<summary><b>How the RAG pipeline answers a question</b></summary>

<p align="center">
  <img src="images/rag_pipeline.png" alt="RAG pipeline diagram" width="840">
</p>

1. **Question** — the user asks in the Streamlit chat.
2. **Retrieve** — the question is embedded with `nomic-embed-text`; FAISS returns the most similar pre-computed insight sentences.
3. **Augment** — retrieved insights plus conversation history are inserted into the prompt as context.
4. **Generate** — the local `phi4` LLM writes the answer, falling back to a *"context is insufficient"* reply for off-topic questions.
5. **Answer** — the response is rendered in the chat and the exchange is added to conversation memory.

**Indexing (startup):** bookings are read from PostgreSQL → Pandas computes revenue, cancellation, geographic, lead-time, ADR, stay-duration, and monthly insights → they are embedded and stored in FAISS (`faiss_index/`).

</details>

> **Note on live updates:** the backend starts a PostgreSQL `LISTEN new_data` listener that refreshes insights when notifications arrive. This repository does **not** include the database trigger that emits those notifications — create one yourself (e.g. `CREATE OR REPLACE FUNCTION notify_new_data() ...`) if you want notification-driven insight refresh.

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+** and pip
- **PostgreSQL** running locally
- **Ollama** with the models used by the backend:

  ```bash
  ollama pull phi4:latest
  ollama pull nomic-embed-text:latest
  ```

### 1. Install dependencies

From the repository root, create and activate a virtual environment, then install the requirements:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

The requirements file may not list every package imported by the app; install anything missing as needed:

```bash
pip install plotly psycopg2-binary langchain
```

### 2. Configure the database

Connection settings are currently hard-coded in `backend/data_gen.py` (`DB_CONFIG`). Update them to match your local PostgreSQL instance before starting the app. Do **not** use real credentials in a shared or production environment.

Create the database and table (the schema demonstrated in `data_cleaning/HBA_Data_Cleaning.ipynb`):

```sql
CREATE TABLE hotel_bookings (
    id SERIAL PRIMARY KEY,
    hotel VARCHAR(50),
    is_canceled INTEGER,
    lead_time INTEGER,
    arrival_date_year INTEGER,
    arrival_date_month VARCHAR(20),
    adr NUMERIC(10, 2),
    stays_in_week_nights INTEGER,
    stays_in_weekend_nights INTEGER,
    country VARCHAR(10),
    revenue NUMERIC(10, 2)
);
```

### 3. Load the sample data

The repository ships with a [sample dataset](Datasets/hotel_bookings_sampled_5k.csv) (5,000 cleaned rows). Load it from the repository root in the same `psql` session:

```text
\copy hotel_bookings (hotel, is_canceled, lead_time, arrival_date_year, arrival_date_month, adr, stays_in_week_nights, stays_in_weekend_nights, country, revenue) FROM 'Datasets/hotel_bookings_sampled_5k.csv' WITH (FORMAT csv, HEADER true)
```

### 4. Run the application

Make sure **Ollama is running**, then start the backend and frontend in separate terminals from the repository root:

```bash
# Terminal 1 — backend (API on http://localhost:8000)
cd backend
uvicorn main:app --reload
```

```bash
# Terminal 2 — frontend (dashboard on http://localhost:8501)
streamlit run frontend/main.py
```

Open **http://localhost:8501** to use the dashboard. The first backend start builds the FAISS index and QA chain, which can take a little while.

---

## 📖 User Guide

### Using the dashboard

1. **Generate the analytics** — click **✨ Generate Analytics Report** in the sidebar. Seven charts appear, either all at once (*All Charts*) or one at a time via the **Choose Your Chart** selector:
   - Revenue Trends · Cancellation Rate · Geographical Distribution · Monthly Booking Trends · Lead Time Trends · ADR Distribution · Stay Duration
2. **Ask questions** — type into the chat box at the bottom of the page (*"Which country has the most bookings?"*). Answers are grounded in the data; off-topic questions get a polite *"context is insufficient"* reply.
3. **Add data** — click **🔥 Create New Booking Record** to insert a synthetic booking. Re-run the analytics to see the new record reflected.
4. **Check health** — visit [http://localhost:8000/api/health](http://localhost:8000/api/health) to confirm the database, vector store, and QA chain are all up.

### Example questions

- *What is the average lead time for the City Hotel?*
- *Which country had the most bookings?*
- *How did total revenue trend in 2016?*
- *What is the cancellation rate in August?*
- *What is the average daily rate for the Resort Hotel?*

### API reference

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/analytics` | Generate the seven Plotly analytics charts (returned as chart JSON). |
| `POST` | `/api/ask` | Answer a question using retrieved booking insights — e.g. `{"question": "What is the average lead time?"}`. |
| `POST` | `/api/generate-data` | Insert a randomly generated booking record. |
| `GET` | `/api/health` | Report database, vector-store, and QA-chain states. |

Interactive API documentation (Swagger UI) is available at [http://localhost:8000/docs](http://localhost:8000/docs) while the backend is running.

---

## 📊 Datasets

| File | Rows | Description |
|---|---|---|
| `Datasets/hotel_bookings.csv` | ~119k | Raw hotel booking dataset |
| `Datasets/hotel_bookings_cleaned.csv` | ~80k | Cleaned dataset produced by the notebook pipeline |
| `Datasets/hotel_bookings_sampled_5k.csv` | 5,000 | Sample used to seed PostgreSQL for this prototype |

---

## 📁 Project Structure

```text
hotel-rag/
├── backend/
│   ├── main.py            # FastAPI app, CORS, router registration
│   ├── analytics.py       # /api/analytics — Plotly chart generation
│   ├── rag.py             # /api/ask — insights, FAISS index, QA chain
│   ├── data_gen.py        # /api/generate-data — synthetic records, DB config, LISTEN/NOTIFY
│   └── health.py          # /api/health — component health checks
├── frontend/
│   └── main.py            # Streamlit dashboard and chat UI
├── data_cleaning/
│   ├── HBA_Data_Cleaning.ipynb   # Cleaning pipeline & PostgreSQL schema
│   └── important.ipynb
├── Datasets/              # Raw, cleaned, and sampled CSV files
├── images/                # Architecture and pipeline diagrams
├── requirements.txt
└── ROADMAP.md             # Product & engineering roadmap
```

---

## 🗺️ Project Map

Module dependency graph extracted with [Graphify](https://graphify.com) (static AST analysis, 42 nodes / 71 edges):

```mermaid
graph LR
    UI["frontend/main.py<br/>Streamlit UI"] -->|"HTTP /api/*"| API["backend/main.py<br/>FastAPI app"]

    API --> AN["backend/analytics.py<br/>📊 /api/analytics"]
    API --> RAG["backend/rag.py<br/>💬 /api/ask · FAISS · QA chain"]
    API --> GEN["backend/data_gen.py<br/>🛠️ /api/generate-data<br/>DB config · LISTEN/NOTIFY"]
    API --> HL["backend/health.py<br/>❤️ /api/health"]

    AN -->|engine| GEN
    RAG -->|engine| GEN
    HL -->|engine| GEN
    HL -->|vector store, QA chain| RAG
    GEN -.->|refresh insights on<br/>new_data notification| RAG

    style UI fill:#eff6ff,stroke:#93c5fd,color:#1d4ed8
    style API fill:#fff7ed,stroke:#fdba74,color:#c2410c
    style AN fill:#fff7ed,stroke:#fdba74,color:#c2410c
    style RAG fill:#fff7ed,stroke:#fdba74,color:#c2410c
    style GEN fill:#fff7ed,stroke:#fdba74,color:#c2410c
    style HL fill:#fff7ed,stroke:#fdba74,color:#c2410c
```

**Call-graph highlights** (from the extracted graph):

- **Architectural hubs** — `update_insights()` (6 edges), `listen_to_notifications()` (5), `startup_event()` (5), `generate_new_data()` (4), `generate_analytics()` (4).
- **Startup wiring** — `startup_event()` in `backend/main.py` triggers both the insight/FAISS rebuild (`update_insights()`) and the PostgreSQL notification listener.
- **No circular imports** detected at the file level.

To regenerate the map after code changes (no API key needed):

```bash
graphify extract . --code-only
graphify cluster-only .
```

---

## 🧪 Testing

No automated test suite is currently included. See the [roadmap](ROADMAP.md) for planned testing work.

---

## ⚠️ Known Limitations

- Database credentials are hard-coded in `backend/data_gen.py` — fine for a local prototype, not for production.
- The requirements file is not fully pinned; install missing packages as noted above.
- The `new_data` PostgreSQL trigger is not included in the repository, so notification-driven insight refresh must be set up manually.
- The FAISS index is rebuilt on every backend start and insight refresh, which adds startup latency.

---

## 🗺️ Roadmap

Planned improvements, testing strategy, and future releases are tracked in [ROADMAP.md](ROADMAP.md).
