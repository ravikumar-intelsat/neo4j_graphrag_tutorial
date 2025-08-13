FROM python:3.11-slim

WORKDIR /app

COPY ./requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

# Copy data files to a specific directory
COPY ./ETL_pipelines /app/ETL_pipelines

CMD ["sh", "./ETL_pipelines/entrypoint.sh"]