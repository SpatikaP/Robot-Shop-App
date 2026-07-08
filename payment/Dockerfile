# Use a Python runtime for the payment service.
FROM python:3.9

# Expose the application port.
EXPOSE 8080

# Run as root for package installation and uwsgi setup.
USER root

# Set the service name for Instana tracing.
ENV INSTANA_SERVICE_NAME=payment

# Set the application working directory.
WORKDIR /app

# Copy dependency requirements first to improve Docker layer caching.
COPY requirements.txt /app/

# Install Python dependencies.
RUN pip install -r requirements.txt

# Copy the application code and uwsgi config.
COPY *.py /app/
COPY payment.ini /app/

# Start the payment service with uWSGI.
CMD ["uwsgi", "--ini", "payment.ini"]

