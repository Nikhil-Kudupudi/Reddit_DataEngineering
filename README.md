# Reddit Data Engineering Pipeline

An Airflow-orchestrated ETL pipeline that pulls the top daily posts from [r/dataengineering](https://www.reddit.com/r/dataengineering/) through the Reddit API, cleans them with pandas, and lands the result as CSV in an AWS S3 data-lake `raw/` zone. The whole stack runs locally in Docker.

## Architecture

```mermaid
flowchart LR
    R[Reddit API<br/>PRAW] -->|top posts of the day| E[reddit_extraction<br/>extract + transform<br/>pandas]
    E -->|CSV in data/output| S[s3_upload<br/>s3fs]
    S --> B[(AWS S3<br/>bucket/raw/)]
    subgraph Airflow on Docker Compose
        E
        S
    end
```

DAG `etl_reddit_pipeline` has two tasks, `reddit_extraction >> s3_upload`:

1. **`reddit_extraction`** connects to Reddit, fetches `top(time_filter='day', limit=100)` from the `dataengineering` subreddit, keeps 11 fields, casts types, and writes `data/output/reddit_<YYYYMMDD>.csv`. It returns the file path through XCom.
2. **`s3_upload`** reads that path from XCom, creates the bucket if it doesn't exist, and uploads the file to `s3://<bucket>/raw/`.

### Extracted fields

`id`, `title`, `score`, `num_comments`, `author`, `created_utc`, `url`, `over_18`, `edited`, `spoiler`, `stickied`

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3 |
| Orchestration | Apache Airflow (CeleryExecutor, API server, scheduler, DAG processor, triggerer, worker) |
| Extraction | PRAW (Reddit API wrapper) |
| Transformation | pandas, NumPy |
| Storage | AWS S3 via `s3fs` (CSV in a `raw/` prefix) |
| Infrastructure | Docker, Docker Compose, PostgreSQL 13 (Airflow metadata), Redis 7.2 (Celery broker) |
| Tooling | `uv` for dependency install in the image, `awscli` |

## Project structure

```
├── dags/reddit_dag.py          # DAG definition: extract >> upload
├── pipelines/                  # Orchestration-level functions called by the DAG
│   ├── reddit_pipeline.py      #   connect -> extract -> transform -> write CSV
│   └── aws_s3_pipeline.py      #   pull file path from XCom -> upload to S3
├── etls/                       # Reusable ETL building blocks
│   ├── reddit_etl.py           #   PRAW connection, extraction, type cleaning, CSV writer
│   └── aws_etl.py              #   S3 connection, bucket creation, upload
├── utils/constants.py          # Reads config/config.conf, defines extracted fields
├── config/
│   ├── config.conf.example     # Template for credentials and paths
│   └── airflow.cfg
├── data/output/                # Sample extracted CSVs
├── Dockerfile                  # apache/airflow image + project requirements
├── docker-compose.yml          # Airflow + Postgres + Redis stack
└── requirements.txt
```

## Getting started

**Prerequisites:** Docker with Compose (4 GB+ RAM available to Docker), a [Reddit API app](https://www.reddit.com/prefs/apps) (client id and secret), and an AWS account with an IAM key that can create and write to an S3 bucket.

1. Clone the repo and create your config from the template:

   ```powershell
   git clone https://github.com/Nikhil-Kudupudi/Reddit_DataEngineering.git
   cd Reddit_DataEngineering
   copy config\config.conf.example config\config.conf
   ```

2. Edit `config/config.conf` and fill in `reddit_client_id`, `reddit_secret_key`, and the `[aws]` section (key id, secret, region, bucket name). This file is git-ignored, so never commit it.

3. Initialise and start Airflow:

   ```powershell
   docker compose up airflow-init
   docker compose up -d --build
   ```

4. Open http://localhost:8080 (default login `airflow` / `airflow`), unpause **`etl_reddit_pipeline`**, and trigger it. The DAG sets no `schedule`, so it runs when you trigger it.

5. Check the output: a CSV appears in `data/output/` and in `s3://<bucket>/raw/`.

To change the subreddit, time window or post count, edit `op_kwargs` on the `reddit_extraction` task in [dags/reddit_dag.py](dags/reddit_dag.py).

## Known limitations

- **Epoch timestamp bug:** `created_utc` is parsed with `pd.to_datetime` without `unit='s'`, so the sample CSVs show `1970-01-01 00:00:01.748…` instead of the real post time. Fix: `pd.to_datetime(df['created_utc'], unit='s')`.
- **Raw zone only:** data stops at CSV in S3. There is no warehouse or query layer yet (Glue, Athena, Redshift and similar are not implemented).
- **Local-dev stack:** `docker-compose.yml` ships with default Airflow credentials and placeholder keys. Do not expose it publicly or use it in production.
- **No tests or data-quality checks** yet.

## Possible next steps

- Fix the timestamp parsing and add a daily `schedule`.
- Write Parquet instead of CSV, partitioned by date.
- Add a Glue/Athena or Redshift step to make the data queryable.
- Add unit tests for `transform_data` and a data-quality task in the DAG.
