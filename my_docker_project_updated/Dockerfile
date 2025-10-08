FROM python:3.11-slim

# create non-root user
RUN useradd -m appuser || true

WORKDIR /app

# copy requirements first for better cache
COPY requirements.txt /app/requirements.txt
RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev curl \
    && pip install --no-cache-dir -r /app/requirements.txt \
    && apt-get remove -y gcc \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

# copy app source
COPY . /app

# change ownership to non-root
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 5000

CMD ["python", "app/app.py"]
