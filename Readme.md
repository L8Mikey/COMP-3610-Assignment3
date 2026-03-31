# COMP 3610 — Practice 3: LLM-Powered Applications & Distributed Computing

An end-to-end intelligent analytics system combining Apache Spark for distributed
data processing, a RAG pipeline over NYC transportation policy documents, and an
LLM-powered query router that combines both into a unified natural language interface.


Setup Instructions:
- Use Google Colab
- Create a folder called `docs` and upload all 7 PDF files into it.
- Run Notebook from top to bottom


System Components:

Spark Analytics
- SparkSession with adaptive query execution and 4GB driver memory
- Data cleaning pipeline with per-step row count reporting
- 5 Spark SQL queries including window functions and cumulative aggregations
- Performance optimisation: caching, partitioned parquet, partition pruning, explain()

RAG Pipeline
- 8 PDF documents loaded with LangChain PyPDFDirectoryLoader
- Chunked at size=1000, overlap=200 using RecursiveCharacterTextSplitter
- Chunk size experiment comparing 500, 1000, and 2000
- Embeddings via sentence-transformers all-MiniLM-L6-v2 (384 dimensions)
- Stored in ChromaDB persisted to /content/chroma_db
- RAG pipeline connected to course LLM server (llama3.3-70b-instruct)
- 10-question evaluation set with retrieval and answer quality scoring

Integrated Application
- LLM-powered query router classifying questions as DATA, DOCUMENT, or HYBRID
- Natural language to Spark SQL handler with retry logic on SQL failure
- End-to-end demo with 6 queries across all three categories
- HYBRID queries combine Spark results and RAG context into unified answers


LLM Server

- Base URL: `https://synapse.sergiomathurin.com/v1`
- Model: `llama3.3-70b-instruct`
- API key generated from Satori



Data Sources:

- NYC Yellow Taxi Trip Records (January 2024) — downloaded programmatically
  from https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet

- NYC TLC Zone Lookup — downloaded programmatically
  from https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

- annual_report_2023.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.nyc.gov/assets/tlc/downloads/pdf/annual_report_2023.pdf&ved=2ahUKEwi9--vGi8uTAxXrRjABHakKCgEQFnoECBgQAQ&usg=AOvVaw2K-zt950JxuRdeNJ-IR08g

- Assessing the NYC Congestion Pricing Policy - w33584.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.nber.org/system/files/working_papers/w33584/w33584.pdf&ved=2ahUKEwi6y-Hai8uTAxUxSDABHbjHHJkQFnoECBwQAQ&usg=AOvVaw22JI2BOXdrxyS9JjDA_alx

- Dynamic ride sharing using traditional taxis and shared autonomous taxis_ A case study of NYC - b35ddb23107531857f65d69021564fdf.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.anylogic.com/upload/iblock/b35/b35ddb23107531857f65d69021564fdf.pdf&ved=2ahUKEwjQiJb_i8uTAxWZQjABHR_aFnEQFnoECBkQAQ&usg=AOvVaw13UgwrMaygEb-FRr9PfsnX

- fhv_congestion_study_report.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.nyc.gov/assets/tlc/downloads/pdf/fhv_congestion_study_report.pdf&ved=2ahUKEwi_gM-MjMuTAxWURjABHYagJ4kQFnoECBsQAQ&usg=AOvVaw1_VZjkOD7ZSDmTcen5B7ov

- ride-hailing_and_urban_transportation.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.sciencedirect.com/science/article/abs/pii/S0166046226000311&ved=2ahUKEwj95N-XjMuTAxUETjABHfEnDnIQFnoECBwQAQ&usg=AOvVaw0y741zwhz6bJdSTgWYcRfZ

- stratplan_compplan.pdf
  from https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.nyc.gov/html/dot/downloads/pdf/stratplan_compplan.pdf&ved=2ahUKEwjkqNqrjMuTAxW-RjABHc5oGoYQFnoECBcQAQ&usg=AOvVaw0-r_6wPirrFBwocWCzNn3U

- Visit The City Record On Line @ http___NYC - TLC_Rules_06_05_24_FINAL_Promulgated-2.pdf