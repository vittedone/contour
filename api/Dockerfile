FROM python:3.12-slim
WORKDIR /app
RUN apt-get update && apt-get upgrade -y \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py sources.py analysis.py reports.py demo.py demo_materials.json dispatch_analysis.py ./
COPY migrations migrations
RUN groupadd --gid 10001 contour && useradd --uid 10001 --gid contour --create-home contour \
    && install -d -o contour -g contour /data/uploads
USER contour
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
