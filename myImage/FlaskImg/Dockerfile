# Use python base
FROM python:3.11-slim

# Set workdir
WORKDIR /app

# Copy requirements and install 
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app source
COPY app.py .

# Expose port
EXPOSE 8080

# Run app
CMD ["python", "app.py"]
