# Frontend HTML Application

This is a simple HTML/JavaScript application that demonstrates frontend-backend communication in a Docker environment.

## Overview

The application consists of a single `index.html` file that provides:

- An introduction to Docker concepts for frontend applications
- A "Ping Backend" button that makes an API call to the backend service
- Real-time feedback on the API response

## Running Locally

### Option 1: Simple HTTP Server (Recommended)

To properly serve the HTML file and allow API calls to the backend, use Python's built-in HTTP server:

```bash
cd apps/frontend
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Option 2: Direct File Opening

You can also open `index.html` directly in your browser by double-clicking the file or using `file://` protocol. However, this may not work for API calls due to CORS restrictions.

## Features

- **Responsive Design**: Works on desktop and mobile devices
- **API Integration**: Demonstrates calling a backend API endpoint
- **Error Handling**: Shows appropriate messages for success/failure scenarios
- **Professional Styling**: Clean, modern UI with gradient backgrounds and smooth animations

## API Endpoint

The frontend calls the backend at `http://localhost:8000/ping` when the button is clicked.

Make sure the backend Flask application is running before testing the API call.

## Docker Integration

This application is designed to be containerized using the `Dockerfile.frontend` in the project root. The Docker container will serve the static files using nginx.