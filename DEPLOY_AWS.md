# Deploying to AWS EC2 (Docker Hub + AWS RDS PostgreSQL)

This guide covers building the Docker image locally, pushing it to Docker Hub (`satyendra899/project-07-sem`), and running it on an **AWS EC2 Ubuntu** instance connected to an **AWS RDS PostgreSQL** database.

---

## 1. Build & Push Image to Docker Hub (Local Machine)
Start **Docker Desktop**, then run from the project root:
```powershell
docker login
docker build -t satyendra899/project-07-sem:latest .
docker push satyendra899/project-07-sem:latest
```

> **Note:** Building on Windows (x86_64) produces a `linux/amd64` image, which matches **`t3.micro` / `t3.small`** EC2 instances. If using an ARM/Graviton instance (`t4g.*`), use `docker buildx build --platform linux/amd64,linux/arm64 -t satyendra899/project-07-sem:latest --push .`.

---

## 2. Create the AWS RDS PostgreSQL Database
1. Open **AWS Console → RDS → Create database**.
2. Choose **Standard create** → Engine type: **PostgreSQL**.
3. Under **Templates**, select **Free tier** (or **Sandbox** / `db.t4g.micro` or `db.t3.micro`).
4. Under **Settings**:
   - **DB instance identifier:** `house-price-db`
   - **Master username:** `postgres`
   - **Master password:** set a strong password.
5. Under **Connectivity**:
   - **VPC:** default VPC (same VPC as your EC2 instance).
   - **Public access:** **No** (EC2 connects privately inside the VPC).
   - **VPC security group:** Create new (e.g. `rds-house-price-sg`).
6. Under **Additional configuration**:
   - **Initial database name:** `house_prediction_db`
7. Click **Create database** and copy the **Endpoint** once status is **Available** (e.g. `house-price-db.xxxxxxxxxxxx.ap-south-1.rds.amazonaws.com`).

---

## 3. Launch the AWS EC2 Instance
1. Open **AWS Console → EC2 → Launch Instance**.
2. **AMI:** **Ubuntu Server 24.04 LTS** (64-bit x86).
3. **Instance type:** **`t3.micro`** or **`t3.small`** (since you pull the pre-built image from Docker Hub, `t3.micro` works smoothly without building).
4. **Network settings:**
   - **VPC:** same VPC as your RDS instance.
   - **Auto-assign public IP:** **Enable**.
   - **Security group** (e.g. `ec2-house-price-sg`) inbound rules:
     - **SSH (TCP 22)** — Source: `My IP`
     - **HTTP (TCP 80)** — Source: `0.0.0.0/0`

---

## 4. Allow EC2 to Connect to RDS
1. Open **AWS Console → RDS → Databases → `house-price-db` → Connectivity & security**.
2. Edit the RDS VPC security group (`rds-house-price-sg`) inbound rules → **Add rule**:
   - **Type:** `PostgreSQL` (Port `5432`)
   - **Source:** Custom → select your EC2 security group (`ec2-house-price-sg`)
3. Save rules.

---

## 5. Install Docker on EC2
SSH into your EC2 instance:
```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Install Docker:
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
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

## 6. Configure `.env` & Run Container on EC2
Create a deployment folder and `.env` on EC2:
```bash
mkdir -p ~/house-price-app && cd ~/house-price-app

cat << 'EOF' > .env
APP_ENV=production
APP_PORT=80
RDS_HOST=house-price-db.xxxxxxxxxxxx.ap-south-1.rds.amazonaws.com
RDS_PORT=5432
RDS_DB=house_prediction_db
RDS_USER=postgres
RDS_PASSWORD=YOUR_RDS_PASSWORD
EOF
```

*(If your Docker Hub repo is private, run `docker login` first.)*

Pull and run the image directly:
```bash
docker pull satyendra899/project-07-sem:latest

docker run -d \
  --name house-price-prediction \
  --restart unless-stopped \
  -p 80:8000 \
  --env-file .env \
  satyendra899/project-07-sem:latest
```

*(Or, if you copy `docker-compose.yml` to `~/house-price-app/`, run `docker compose pull && docker compose up -d`.)*

Check logs:
```bash
docker logs -f house-price-prediction
```

---

## 7. Verify RDS Connection & App
Open in your browser (replace `<EC2-PUBLIC-IP>`):
- **Web App UI:** `http://<EC2-PUBLIC-IP>/app`
- **Health Check:** `http://<EC2-PUBLIC-IP>/health` — confirm `"database_type": "PostgreSQL"` and `"model_loaded": true`
- **Swagger API Docs:** `http://<EC2-PUBLIC-IP>/docs`

---

## 8. Updating the Deployment
Locally:
```powershell
docker build -t satyendra899/project-07-sem:latest .
docker push satyendra899/project-07-sem:latest
```
On EC2:
```bash
docker pull satyendra899/project-07-sem:latest
docker stop house-price-prediction && docker rm house-price-prediction
docker run -d --name house-price-prediction --restart unless-stopped -p 80:8000 --env-file ~/house-price-app/.env satyendra899/project-07-sem:latest
```
