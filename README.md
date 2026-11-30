# Atelier PySpark : requêtes sur les taxis de New York

Spark SQL et API DataFrame sur les Yellow Taxi Trip Records (janvier 2025, NYC TLC).

## Prérequis
- Java 21
- [uv](https://docs.astral.sh/uv/)

## Installation
```powershell
uv sync
mkdir data
curl.exe -L -o data/yellow_tripdata_2025-01.parquet https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-01.parquet
curl.exe -L -o data/taxi_zone_lookup.csv https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv
```

## Utilisation
Ouvrir `notebook/atelier.ipynb` avec le kernel `.venv`.

