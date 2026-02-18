# FlaskShield_web_app

Multi-container web app using Flask, NGINX as a reverse proxy, and Docker Compose. Shows how to properly structure an app in containers rather than dumping everything into one.

---

## Why this setup

Running Flask directly on port 5000 and exposing it to the internet is fine for local dev, but that's not how it works in production. NGINX sits in front, handles all incoming traffic, and proxies it back to Flask internally. Flask never touches the outside world directly.

This is the same pattern you'd see with Gunicorn + NGINX on a real server, or an API gateway in front of Lambda. The concept is the same.

---

## Architecture

```
Browser request
      |
      v
NGINX (port 80)  <-- only thing exposed externally
      |
      v  proxy_pass http://app:5000
Flask app (port 5000)  <-- internal only, not reachable from outside
      |
      v
/health endpoint  <-- returns JSON status
```

---

## What's in each container

| Container | What it does | Port |
|---|---|---|
| nginx | Reverse proxy, handles all external traffic | 80 |
| flask-app | Python web app, handles requests | 5000 (internal) |

---

## Features

- NGINX reverse proxy config with proper header forwarding
- - Flask /health endpoint that returns JSON (useful for load balancers and monitoring)
  - - Containers talk to each other over a private Docker bridge network
    - - `restart: always` policy so services come back if they crash
      - - python:3.11-slim image to keep the container small
        - - Single `docker compose up` to run the whole thing
         
          - ---

          ## Tech

          - NGINX 1.25 (Alpine)
          - - Flask 3.0 / Python 3.11
            - - Docker 24+
              - - Docker Compose v2
               
                - ---

                ## Project layout

                ```
                docker-web-app/
                |- docker-compose.yml     # defines both services, the network, restart policies
                |- nginx/
                |  |- nginx.conf          # reverse proxy config
                |- app/
                |  |- Dockerfile
                |  |- app.py              # Flask routes including /health
                |  |- requirements.txt
                |- screenshots/
                   |- app.png
                   |- health.png
                ```

                ---

                ## Running it

                ```bash
                git clone https://github.com/ashllybr/docker-web-app.git
                cd docker-web-app
                docker compose up -d
                docker compose ps
                ```

                | URL | What you'll see |
                |---|---|
                | http://localhost | Main app via NGINX |
                | http://localhost/health | JSON health response |

                ```bash
                docker compose down
                ```

                ---

                ## Key config bits

                NGINX resolves `app` by container name, Docker's internal DNS handles it:

                ```nginx
                upstream flask_app {
                    server app:5000;
                }
                server {
                    listen 80;
                    location / {
                        proxy_pass http://flask_app;
                        proxy_set_header Host $host;
                        proxy_set_header X-Real-IP $remote_addr;
                    }
                }
                ```

                Health endpoint in Flask:

                ```python
                @app.route('/health')
                def health():
                    return jsonify({"status": "healthy", "service": "flask-app"}), 200
                ```

                ---

                ## Screenshots

                ### App
                ![App screenshot](screenshots/app.png)

                ### Health check
                ![Health check](screenshots/health.png)

                ---

                ## What I'd add next

                - [ ] SSL with Let's Encrypt via Certbot
                - [ ] - [ ] Swap Flask dev server for Gunicorn
                - [ ] - [ ] Prometheus /metrics endpoint
                - [ ] - [ ] Multi-stage Docker build to shrink the image further
                - [ ] - [ ] GitHub Actions to build and push the image on commit
               
                - [ ] ---
               
                - [ ] ## Skills this covers
               
                - [ ] Docker Compose, NGINX reverse proxy config, container networking, health monitoring patterns, production web architecture basics
               
                - [ ] ---
               
                - [ ] ## License
               
                - [ ] MIT
               
                - [ ] ---
               
                - [ ] ## Author
               
                - [ ] Alex Brian - DevOps and cloud engineer
               
                - [ ] ashllybr01@gmail.com | github.com/ashllybr
