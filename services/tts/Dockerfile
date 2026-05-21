FROM python:3.11-slim

ENV DEBIAN_FRONTEND=noninteractive

# System deps: espeak-ng (phonemization), ffmpeg (audio conversion)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        espeak-ng \
        ffmpeg \
        libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# # Upgrade pip, then install Python deps (layer catching)
# COPY requirements.txt .
# RUN pip install --no-cache-dir --upgrade pip && \
#     pip install --no-cache-dir -r requirements.txt

# 1. Copy the requirements file first.
COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY src/ src/

# Models are downloaded on first run and cache via volume mount
ENV PYTHONUNBUFFERED=1
ENV HF_HOME=/app/models

EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]