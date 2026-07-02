# Flask + MySQL App

A multi-container application demonstrating a Flask web app connected to a MySQL database using Docker Compose.

## Tech Stack
- Python (Flask)
- MySQL 8
- Docker & Docker Compose

## Features
- Flask web server running on port 5000
- MySQL database with persistent storage (volumes)
- Environment variable based configuration

## How to Run
\`\`\`bash
docker-compose up
\`\`\`
Then visit: http://localhost:5000

## Project Structure
- `app.py` - Flask application
- `Dockerfile` - Builds the Flask app image
- `docker-compose.yml` - Defines app + MySQL services
- `requirements.txt` - Python dependencies
