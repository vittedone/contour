FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends libgomp1 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY extract.py tasks.py semantic.py embeddings.py ./
RUN groupadd --gid 10001 contour && useradd --uid 10001 --gid contour --create-home contour \
    && install -d -o contour -g contour /data/uploads /models
USER contour
CMD ["sh", "-c", "exec rq worker --path /app --url \"$REDIS_URL\" contour"]
