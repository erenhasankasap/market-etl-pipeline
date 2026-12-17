# Market ETL Pipeline

A Python worker downloads five days of daily AAPL prices with yfinance, transforms the data with pandas, and stores it in PostgreSQL 15. Docker Compose runs the worker and database together.

[Python worker](app/main.py) · [Compose configuration](docker-compose.yaml)

## Data flow

1. **Extract** daily open, high, low, close, and volume data for the ticker configured in `app/main.py`.
2. **Transform** the pandas MultiIndex into flat columns and convert prices and volumes to database-compatible numeric types.
3. **Load** rows into `market_data` with SQLAlchemy. The worker commits the transaction on success and rolls it back on error.

PostgreSQL stores its data in the named volume `db_data`. Restarting the containers keeps existing rows. The worker currently inserts records without checking for overlapping dates, so repeated runs can create duplicates.

## Run locally

Install Git, Docker, and Docker Compose. Use an isolated development environment and keep the sample database configuration local.

```bash
git clone https://github.com/erenhasankasap/market-etl-pipeline.git
cd market-etl-pipeline
docker compose up -d --build
docker compose logs
docker compose exec postgres psql -U eren -d market-data
```

In psql, inspect the loaded rows and check the ticker count.

```sql
SELECT * FROM market_data LIMIT 5;
SELECT ticker, COUNT(*) AS rows_loaded FROM market_data GROUP BY ticker;
```

Exit psql with `\q`. Run `docker compose down` to stop the services while retaining the volume.

## Roadmap

- Add a unique key for ticker and trading date and use PostgreSQL upserts for repeatable loads.
- Move ticker selection into configuration and schedule runs with cron or Airflow.
- Explore time-series models, volatility analysis, classification, and cross-asset correlations in separate research notebooks.

## Author

Eren Hasan Kasap · Mathematical Engineering, Yıldız Technical University

[LinkedIn](https://www.linkedin.com/in/erenkasap/) · [Portfolio](https://www.erenhasankasap.tech/)
