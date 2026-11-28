# Hotel Booking Analytics & RAG

A local prototype for exploring hotel booking data through an interactive analytics dashboard and natural-language question answering. The application combines a Streamlit frontend, a FastAPI service, PostgreSQL, and a retrieval-augmented generation (RAG) pipeline backed by FAISS and Ollama.

> **Project status:** Local prototype. See the [Product and Engineering Roadmap](ROADMAP.md) for proposed improvements and future releases.

## Capabilities

- View seven Plotly charts covering revenue, cancellation rates, booking countries, lead time, average daily rate (ADR), stay duration, and monthly booking volume.
- Ask questions about booking data. The backend builds textual insights from the database, embeds them with Ollama, retrieves relevant entries from FAISS, and generates an answer with Ollama.
- Add a randomly generated booking through the API.
- Check the reported database, vector-store, and question-answering component states.
- Explore the data preparation and schema examples in `data_cleaning/`.

The included [sample dataset](Datasets/hotel_bookings_sampled_5k.csv) can be loaded into PostgreSQL. The architecture diagram is available at [images/hotel_booking_architecture.png](images/hotel_booking_architecture.png).

## Architecture

1. The Streamlit UI sends requests to the FastAPI service at `http://localhost:8000/api`.
2. The API reads and writes booking records in the PostgreSQL `hotel_bookings` table.
3. On startup, the backend builds analytics insights, a FAISS vector store, and the RAG question-answering chain. Ollama provides embeddings (`nomic-embed-text:latest`) and text generation (`phi4:latest`).
4. The frontend displays the API's Plotly chart data and question-answering responses.

The backend starts a PostgreSQL listener for notifications on the `new_data` channel. This repository does not define a database trigger that emits those notifications; set up such a trigger separately if notification-driven insight refresh is required.

## Requirements

- Python and pip
- PostgreSQL
- Ollama, with the models used by the backend:
  ```bash
  ollama pull phi4:latest
  ollama pull nomic-embed-text:latest
  ```

The PostgreSQL connection settings are currently hard-coded in `backend/data_gen.py`; update them to match your local database before starting the application. Do not use development credentials in a shared or production environment.

## Setup

From the repository root, create and activate a virtual environment, then install the project requirements:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

The current requirements file does not list every package imported by the application. Install the missing runtime packages as needed:

```bash
pip install plotly psycopg2-binary langchain
```

Create the database and table using the schema demonstrated in `data_cleaning/HBA_Data_Cleaning.ipynb`. For a local PostgreSQL installation, create a database named `hotel_db`, then connect to it with `psql` and run:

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

From the repository root, load the included sample CSV in the same `psql` session:

```text
\copy hotel_bookings (hotel, is_canceled, lead_time, arrival_date_year, arrival_date_month, adr, stays_in_week_nights, stays_in_weekend_nights, country, revenue) FROM 'Datasets/hotel_bookings_sampled_5k.csv' WITH (FORMAT csv, HEADER true)
```

Start Ollama before launching the application. Run the backend and frontend in separate terminals from the repository root:

```bash
cd backend
uvicorn main:app --reload
```

```bash
streamlit run frontend/main.py
```

Open [http://localhost:8501](http://localhost:8501) to use the dashboard.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/analytics` | Generate the seven Plotly analytics charts. |
| `POST` | `/api/ask` | Answer a question using retrieved booking insights. Send JSON such as `{"question":"What is the average lead time?"}`. |
| `POST` | `/api/generate-data` | Insert a randomly generated booking record. |
| `GET` | `/api/health` | Report the database, vector-store, and QA-chain states. |

Interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs) while the backend is running.

## Project layout

```text
backend/        FastAPI routes, analytics, data generation, and RAG setup
frontend/       Streamlit dashboard and chat interface
Datasets/       Booking CSV files, including the sampled dataset
data_cleaning/  Data-cleaning notebooks and example PostgreSQL schema
images/         Architecture diagram
```

## Tests

No automated test suite is currently included in the repository.


