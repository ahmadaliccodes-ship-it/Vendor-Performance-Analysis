# Vendor Performance Analysis

<p align="center">
  <img src="assets/readme-banner.svg" alt="Vendor Performance Analysis banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Analysis-Pandas%20%7C%20NumPy-150458?logo=pandas&logoColor=white" alt="Pandas and NumPy">
  <img src="https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License">
</p>

## About

This project analyzes vendor and inventory performance using Python, SQL, and SQLite. Raw CSV data is ingested into a local database, cleaned and explored, then transformed into a vendor-level summary for performance analysis.

The project focuses on measures such as sales and purchase amounts, gross profit, profit margin, stock turnover, sales-to-purchase ratio, freight costs, and unsold inventory. Database operations are supported by detailed logging to make ingestion and processing steps easier to monitor and troubleshoot.

## Project Pipeline

```mermaid
flowchart LR
    A[("📁 Raw CSV Data\n(data/*.csv)")] --> B["⚙️ Data Ingestion\n(ingestion_db.py / .ipynb)"]
    B --> C[("🗄️ SQLite Database\n(inventory.db)")]
    B -.-> L["📝 Activity Logging\n(logs/ingestion_db.log)"]
    C --> D["🧹 Cleaning & EDA\n(EDA.ipynb)"]
    D --> E["📊 Vendor Summary\n(get_vendor_summary.py)"]
    E --> F["📈 Performance Analysis\n(Vendor Performance Analysis.ipynb)"]
    F --> G["🚀 Power BI Dashboard\n(Future Enhancement)"]

    classDef data fill:#0f2b46,stroke:#2dd4bf,stroke-width:2px,color:#fff;
    classDef process fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef log fill:#334155,stroke:#f59e0b,stroke-width:1px,stroke-dasharray: 4 4,color:#fef3c7;
    classDef future fill:#1e1b4b,stroke:#a855f7,stroke-width:2px,stroke-dasharray: 5 5,color:#e9d5ff;

    class A,C data;
    class B,D,E,F process;
    class L log;
    class G future;
```

## Dataset

Because one of the CSV files exceeds GitHub's file size limit, all raw data files are hosted on Google Drive.

- **Download Link:** [Vendor Performance Analysis Dataset (Google Drive)](https://drive.google.com/drive/folders/1WdYr69mT02W2IZbyG7BOXZfppi_98uya?usp=drive_link)

After downloading, place all six `.csv` files inside the `data/` folder before running the ingestion notebook.

## Folder Structure

```text
project/
├── assets/
│   ├── readme-banner.svg                 # README banner
│   └── mit-license.svg                   # Styled MIT License scroll
├── logs/
│   ├── get_vendor_summary.py             # Vendor summary generation script
│   ├── ingestion_db.log                  # Database ingestion logs
│   └── ingestion_db.py                   # Database ingestion script
├── EDA.ipynb                             # Data exploration and preparation
├── ingestion_db.ipynb                    # Data ingestion into SQLite
├── inventory.db                          # SQLite database (generated locally)
├── README.md                             # Project documentation
├── LICENSE                               # Standard MIT License text
└── Vendor Performance Analysis.ipynb     # Vendor performance analysis & insights
```

> **Note:** Local cache directories (`__pycache__/`, `.ipynb_checkpoints/`) are omitted from this tree. Generated database files and large raw datasets are excluded from version control due to GitHub file size limits.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/ahmadaliccodes-ship-it/Vendor-Performance-Analysis.git
cd <your-repository>
```

### 2. Download the dataset

Download all `.csv` files from the [Google Drive folder](https://drive.google.com/drive/folders/1WdYr69mT02W2IZbyG7BOXZfppi_98uya?usp=drive_link) and place them inside the `data/` directory of the project.

### 3. Create and activate a virtual environment

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r req.txt
```

### 5. Run the notebooks

Start Jupyter Notebook or JupyterLab:

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. `ingestion_db.ipynb` — ingest the CSV files from `data/` into the SQLite database (`inventory.db`).
2. `EDA.ipynb` — inspect, clean, and explore the database tables.
3. `Vendor Performance Analysis.ipynb` — generate vendor summary metrics and analyze performance.

Make sure all raw `.csv` files are placed in the `data/` directory before running the ingestion notebook.

## Logging

Logging is implemented for database ingestion and vendor summary processing. Log records include timestamps and severity levels, helping track operations and diagnose failures.

Logs are written to the `logs/` directory:

- `logs/ingestion_db.log`

## Tools & Technologies

- **Python** — data ingestion, cleaning, analysis, and visualization
- **Pandas / NumPy** — data manipulation and analysis
- **SQLite / SQL** — local database storage, joins, aggregations, and summary tables
- **Jupyter Notebook** — interactive workflow and analysis
- **Matplotlib / Seaborn** — exploratory visualizations
- **SciPy** — statistical analysis

## Future Enhancements

- **Power BI Dashboard:** An interactive Power BI dashboard is planned to visualize key vendor KPIs—such as total sales, gross profit, profit margins, stock turnover rates, and freight costs—enabling stakeholders to filter by vendor, brand, and time period for executive reporting.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<p align="center">
  <img src="assets/mit-license.svg" alt="MIT License - Copyright 2026 Ahmad Ali" width="420">
</p>