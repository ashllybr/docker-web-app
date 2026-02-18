# 🐳 FlaskShield — Containerized Web App with NGINX Reverse Proxy

> A production-pattern multi-container application using Flask, NGINX, and Docker Compose — demonstrating real-world container orchestration, service isolation, and zero-downtime deployment strategies.
>
> ---
>
> ## 🎯 What This Project Solves
>
> Running a web app in a single container is fine for learning — but not for production. This project shows how real applications are structured: with a dedicated reverse proxy, isolated application containers, health monitoring, and a clean separation of concerns that makes scaling and debugging straightforward.
>
> ---
>
> ## 🏗️ Architecture
>
> ```
>               ┌──────────────────────────────────────┐
>               │          Docker Host (Linux)          │
>               │                                      │
>   Client ───► │  NGINX (Port 80)  ← Reverse Proxy   │
>               │       ↓                              │
>               │  Flask App (Port 5000)               │
>               │       ↓                              │
>               │  /health endpoint → JSON response    │
>               └──────────────────────────────────────┘
> ```
>
> | Container    | Role                       | Port |
> |--------------|----------------------------|------|
> | `nginx`      | Reverse proxy & entry point | 80   |
> | `flask-app`  | Python web application      | 5000 |
>
> NGINX sits in front of Flask, handling all incoming traffic — Flask never exposes itself directly to the outside world.
>
> ---
>
> ## 🔥 Features
>
> - **Reverse Proxy Pattern** — NGINX routes all external traffic to Flask internally
> - - **Service Isolation** — Each service runs in its own container with dedicated responsibilities
>   - - **Health Check Endpoint** — `/health` returns JSON status for uptime monitoring
>     - - **Docker Compose Orchestration** — Single command spins up the entire stack
>       - - **Auto-restart Policies** — Services recover automatically on failure (`restart: always`)
>         - - **Custom Bridge Networking** — Containers communicate over an isolated internal Docker network
>           - - **Minimal Image Size** — Flask app uses `python:3.11-slim` to keep images lean
>            
>             - ---
>
> ## 🛠️ Tech Stack
>
> | Layer         | Technology              |
> |---------------|-------------------------|
> | Web Server    | NGINX 1.25 (Alpine)     |
> | App Framework | Flask 3.0 (Python 3.11) |
> | Containers    | Docker 24+              |
> | Orchestration | Docker Compose v2       |
> | OS            | Ubuntu 22.04 / WSL2     |
>
> ---
>
> ## 📁 Project Structure
>
> ```
> docker-web-app/
> ├── docker-compose.yml        # Defines all services, networks, volumes
> ├── nginx/
> │   └── nginx.conf            # NGINX reverse proxy config
> ├── app/
> │   ├── Dockerfile            # Flask container build instructions
> │   ├── app.py                # Flask app with routes + health check
> │   └── requirements.txt      # Python dependencies
> └── screenshots/
>     ├── app.png               # App running in browser
>     └── health.png            # /health endpoint response
> ```
>
> ---
>
> ## 🚀 Quick Start
>
> **Prerequisites:** Docker 24+ and Docker Compose v2
>
> ```bash
> # Clone the repo
> git clone https://github.com/ashllybr/docker-web-app.git
> cd docker-web-app
>
> # Start all services
> docker compose up -d
>
> # Verify containers are running
> docker compose ps
> ```
>
> | Endpoint      | URL                     | Description                  |
> |---------------|-------------------------|------------------------------|
> | Main App      | http://localhost        | Served via NGINX on port 80  |
> | Health Check  | http://localhost/health | JSON uptime/status response  |
>
> ```bash
> # Stop and remove containers
> docker compose down
> ```
>
> ---
>
> ## 🔧 Key Configuration Highlights
>
> **NGINX Reverse Proxy** (`nginx/nginx.conf`)
> ```nginx
> upstream flask_app {
>     server app:5000;
> }
> server {
>     listen 80;
>     location / {
>         proxy_pass http://flask_app;
>         proxy_set_header Host $host;
>         proxy_set_header X-Real-IP $remote_addr;
>     }
> }
> ```
> NGINX resolves the `app` container by name — Docker's internal DNS handles it without hardcoded IPs.
>
> **Health Check Endpoint** (`app/app.py`)
> ```python
> @app.route('/health')
> def health():
>     return jsonify({"status": "healthy", "service": "flask-app"}), 200
> ```
> This pattern mirrors what Kubernetes readiness probes, AWS ECS health checks, and load balancers use.
>
> ---
>
> ## 📸 Screenshots
>
> ### Web Application
> ![Application Screenshot](screenshots/app.png)
>
> ### Health Check Response
> ![Health Check](screenshots/health.png)
>
> ---
>
> ## 💡 Design Decisions
>
> | Decision | Why |
> |---|---|
> | NGINX as reverse proxy | Mirrors production setups — Flask dev server is not production-safe |
> | `python:3.11-slim` base | Reduces image from ~900MB to ~150MB |
> | Internal Docker network | Services talk to each other without exposing internal ports |
> | Restart policy: `always` | Auto-recovery without human intervention |
> | `/health` endpoint | Enables monitoring integrations (Prometheus, UptimeRobot, k8s probes) |
>
> ---
>
> ## 🔮 What I'd Add Next (Production Hardening)
>
> - [ ] SSL/TLS via NGINX + Let's Encrypt (Certbot)
> - [ ] - [ ] Gunicorn WSGI server to replace Flask's dev server
> - [ ] - [ ] Docker secrets for credentials instead of environment variables
> - [ ] - [ ] Prometheus `/metrics` endpoint for observability
> - [ ] - [ ] Multi-stage Docker build to further reduce image size
> - [ ] - [ ] CI/CD pipeline with GitHub Actions for automated container builds
>
> - [ ] ---
>
> - [ ] ## 🔑 Skills Demonstrated
>
> - [ ] - Docker multi-container architecture with Docker Compose
> - [ ] - NGINX reverse proxy configuration and tuning
> - [ ] - Service isolation and internal container networking
> - [ ] - Health monitoring endpoint design
> - [ ] - Production-style multi-tier application structure
> - [ ] - Linux system administration in containerized environments
>
> - [ ] ---
>
> - [ ] ## 📜 License
>
> - [ ] MIT — Free to use for learning and portfolio work.
>
> - [ ] ---
>
> - [ ] ## 👤 Author
>
> - [ ] **Alex Brian** — DevOps & Cloud Engineer
>
> - [ ] 📧 ashllybr01@gmail.com | 💻 [GitHub](https://github.com/ashllybr)
>
> - [ ] ---
>
> - [ ] ⭐ *Star this repo if it helped you understand how real containerized apps are structured!*
