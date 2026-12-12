# Deploying to AWS EC2 (Docker + PostgreSQL)

This guide covers deploying the **House Price Prediction System** on an **AWS EC2 Ubuntu** instance using Docker, connected to a **PostgreSQL** database (AWS RDS, Supabase, or Neon).

---

## 1. Prerequisites
- An AWS account with permissions to launch EC2 (and optionally RDS).
- Your code pushed to GitHub (`git push origin main`), including `Dockerfile`, `.dockerignore`, and `docker-compose.yml`.
- A PostgreSQL connection string (`DATABASE_URL`), e.g. from **AWS RDS (PostgreSQL)**, **Supabase**, or **Neon**:
  ```text
  postgresql://USERNAME:PASSWORD@HOST:5432/DB_NAME?sslmode=require
  ```

---

## 2. Launch an AWS EC2 Instance
1. Open **AWS Console → EC2 → Launch Instance**.
2. Choose **Ubuntu Server 24.04 LTS** (64-bit x86).
3. Instance type: **`t3.small`** (recommended for XGBoost + FastAPI; `t3.micro` may need a 1–2 GB swap file during image build/pip install).
4. Create or select a **Key Pair** (`.pem`) so you can SSH in.
5. Configure **Security Group** inbound rules:
   - **SSH (22)** — Source: `My IP`
   - **HTTP (80)** — Source: `0.0.0.0/0` (for the web app)
   - **HTTPS (443)** — Source: `0.0.0.0/0` (optional, if adding a domain + SSL)
6. If using **AWS RDS PostgreSQL**, allow inbound TCP **5432** on the RDS Security Group from your EC2 instance's Security Group.

---

## 3. Install Docker on the EC2 Instance
SSH into your EC2 instance:
```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Install Docker and the Docker Compose plugin:
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
```

---

## 4. Clone the Repository & Configure `.env`
```bash
git clone https://github.com/SatyendraPrajapati456/model_comparation_for_perdiction.git
cd model_comparation_for_perdiction
```

Create `.env` on the EC2 instance (do **not** commit `.env` to Git):
```bash
cat << 'EOF' > .env
APP_ENV=production
APP_PORT=80
DATABASE_URL=postgresql://USERNAME:PASSWORD@HOST:5432/DB_NAME?sslmode=require
EOF
```

---

## 5. Build and Start the Container
```bash
docker compose up -d --build
```

Check container status and logs:
```bash
docker compose ps
docker compose logs -f
```

---

## 6. Verify the Deployment
From your browser or terminal, replace `<EC2-PUBLIC-IP>` with your instance's public IPv4 address:
- **Web App UI:** `http://<EC2-PUBLIC-IP>/app`
- **Health Check:** `http://<EC2-PUBLIC-IP>/health` (confirm `"database_type": "PostgreSQL"` and `"model_loaded": true`)
- **Swagger API Docs:** `http://<EC2-PUBLIC-IP>/docs`

SQLAlchemy automatically creates the `predictions` table in PostgreSQL on first startup.

---

## 7. Updating After Code Changes
```bash
cd ~/model_comparation_for_perdiction
git pull origin main
docker compose up -d --build
```
