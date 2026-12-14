# Two-Tier Flask & MySQL Application on AWS

A containerized two-tier web application built with **Python (Flask)** and **MySQL**, featuring a custom HTML frontend and orchestrated using **Docker Compose** on an **AWS EC2 Free Tier** instance.

## Architecture & Tech Stack
* **Frontend:** Custom HTML/CSS interface (`templates/`)
* **Backend:** Python 3.13, Flask 3.1, Gunicorn, PyMySQL
* **Database:** MySQL 8.4 with persistent Docker volume
* **Containerization:** Docker & Docker Compose
* **Cloud Infrastructure:** AWS EC2 (Ubuntu, Free Tier)

## Quick Start on AWS EC2
1. Clone this repository:
   ```bash
   git clone https://github.com
   cd two-tier-flask-app
   ```
2. Build and launch the containers:
   ```bash
   docker compose up -d --build
   ```
3. Visit `http://<YOUR-EC2-PUBLIC-IP>:5000` in your browser.
