# Two-Tier Flask & MySQL Application on AWS

A containerized two-tier web application built with **Python (Flask)** and **MySQL**, featuring a custom HTML frontend and orchestrated using **Docker Compose** on an **AWS EC2 Free Tier** instance.

## Architecture & Tech Stack
* **Frontend:** Custom HTML/CSS interface (`templates/`)
* **Backend:** Python 3.13, Flask 3.1, Gunicorn, PyMySQL
* **Database:** MySQL 8.4 with persistent Docker volume
* **Containerization:** Docker & Docker Compose
* **Cloud Infrastructure:** AWS EC2 (Ubuntu, Free Tier)

## Application Endpoints

| Route | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Renders the web UI, displays stored messages, and shows the active container ID |
| `/submit` | `POST` | Saves a new message to MySQL and returns JSON |
| `/health` | `GET` | Health check endpoint returning `{"status": "ok"}` |

## Quick Start on AWS EC2
1. **Configure AWS Security Group:** Allow inbound TCP traffic on **Port 22** (SSH) and **Port 5000** (Application).
2. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd two-tier-flask-app
   ```
3. **Build and launch the containers:**
   ```bash
   docker compose up -d --build
   ```
4. **Access the app:** Open `http://<YOUR-EC2-PUBLIC-IP>:5000` in your browser.
