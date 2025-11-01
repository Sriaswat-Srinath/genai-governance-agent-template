# Stage 1: Build Environment
FROM python:{{ cookiecutter.python_version }}-slim

# Set working directory
WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the source code
COPY src /app/src
COPY models /app/models
COPY configs /app/configs

# Command to run the API service
CMD ["uvicorn", "src.api:app", "--host", "0.0.0.0", "--port", "8000"]
