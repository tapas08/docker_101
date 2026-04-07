# Backend Flask Application

This is a simple Flask application that provides a REST API with a `/ping` endpoint.

## Setup

### Prerequisites

#### Linux
If `python3-venv` is not installed, install it:

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install python3-venv
```

**CentOS/RHEL/Fedora:**
```bash
sudo yum install python3-venv  # or dnf for newer versions
```

#### Windows
venv is included with Python 3.3+. If you have Python installed, venv should be available. No additional installation is needed.

### 1. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 2. Activate the Virtual Environment

**On macOS/Linux:**
```bash
source venv/bin/activate
```

**On Windows:**
```bash
venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

## Running the Application

### Start the Flask App

```bash
python app.py
```

The application will start on `http://localhost:8000`.

### Test the API

Visit `http://localhost:8000/ping` in your browser or use curl:

```bash
curl http://localhost:8000/ping
```

Expected response:
```json
{
  "message": "pong"
}
```

## Deactivating the Virtual Environment

When you're done, deactivate the virtual environment:

```bash
deactivate
```
