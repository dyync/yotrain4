FROM python:3.10-slim

WORKDIR /usr/src/app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 1378

# Run the application with uvicorn instead of python for better production performance
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "1378", "--reload"]