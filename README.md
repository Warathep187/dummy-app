# Dummy App

A lightweight nginx-based dummy application for testing purposes.


## Quick Start

### Build the Docker image

```bash
docker build -t warathep187/dummy-app:v1.0.0 .
```

### Access the application

- Main page: http://localhost:80 (Landing page with app information)
- Health check: http://localhost:80/health (Returns plain text "OK")
- Status endpoint: http://localhost:80/status (Returns JSON status response)
