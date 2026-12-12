# Deploying to AWS EC2 (Docker) + AWS RDS (PostgreSQL)

This guide covers deploying the **House Price Prediction System** on an **AWS EC2 Ubuntu** instance using Docker, backed by an **AWS RDS PostgreSQL** database.

---

## 1. Create the AWS RDS PostgreSQL Database
1. Open **AWS Console → RDS → Create database**.
2. Choose **Standard create** → Engine type: **PostgreSQL**.
3. Under **Templates**, select **Free tier** (or **Sandbox** / `db.t4g.micro` or `db.t3.micro`).
4. Under **Settings**:
   - **DB instance identifier:** `house-price-db`
   - **Master username:** `postgres`
   - **Master password:** set a strong password (save it for `.env`).
5. Under **Connectivity**:
   - **VPC:** keep the default VPC (the same VPC you will launch EC2 in).
   - **Public access:** **No** (recommended; EC2 connects privately inside the VPC).
   - **VPC security group:** Create new (e.g. `rds-house-price-sg`).
6. Expand **Additional configuration**:
   - **Initial database name:** `house_prediction_db`
7. Click **Create database** and wait until status becomes **Available**, then copy the **Endpoint** (e.g. `house-price-db.xxxxxxxxxxxx.ap-south-1.rds.amazonaws.com`).

---

## 2. Launch the AWS EC2 Instance
1. Open **AWS Console → EC2 → Launch Instance**.
2. **AMI:** **Ubuntu Server 24.04 LTS** (64-bit x86).
3. **Instance type:** **`t3.small`** (recommended for XGBoost + FastAPI; `t3.micro` works if you add a 1–2 GB swap file before building).
4. **Network settings:**
   - **VPC:** same VPC as your RDS instance.
   - **Auto-assign public IP:** **Enable**.
   - **Security group** (e.g. `ec2-house-price-sg`) inbound rules:
     - **SSH (TCP 22)** — Source: `My IP`
     - **HTTP (TCP 80)** — Source: `0.0.0.0/0`
     - **HTTPS (TCP 443)** — Source: `0.0.0.0/0` (optional, if configuring Nginx + TLS)

---

## 3. Allow EC2 to Connect to RDS (Security Group Rule)
1. Open **AWS Console → RDS → Databases → `house-price-db` → Connectivity & security**.
2. Click the RDS VPC security group (`rds-house-price-sg`) → **Edit inbound rules** → **Add rule**:
   - **Type:** `PostgreSQL` (Port `5432`)
   - **Source:** Custom → select your EC2 security group (`ec2-house-price-sg`)
3. Save rules.

---

## 4. Install Docker on EC2
SSH into your EC2 instance:
```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Install Docker and Docker Compose:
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

## 5. Clone the Project & Configure AWS RDS in `.env`
```bash
git clone https://github.com/SatyendraPrajapati456/model_comparation_for_perdiction.git
cd model_comparation_for_perdiction
```

Create `.env` on the EC2 instance (using `RDS_*` variables avoids URL-encoding issues if your password contains special characters like `@`, `#`, or `/`, and automatically enables `sslmode=require`):
```bash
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

*(Alternatively, you can set `DATABASE_URL=postgresql://postgres:YOUR_RDS_PASSWORD@<RDS_ENDPOINT>:5432/house_prediction_db?sslmode=require` instead of the `RDS_*` keys.)*

---

## 6. Build and Start the Container
```bash
docker compose up -d --build
```

Check container status and logs:
```bash
docker compose ps
docker compose logs -f
```

---

## 7. Verify RDS Connection & App
Open in your browser (replace `<EC2-PUBLIC-IP>`):
- **Web App UI:** `http://<EC2-PUBLIC-IP>/app`
- **Health Check:** `http://<EC2-PUBLIC-IP>/health` — confirm `"database_type": "PostgreSQL"` and `"model_loaded": true`
- **Swagger API Docs:** `http://<EC2-PUBLIC-IP>/docs`

SQLAlchemy automatically creates the `predictions` table in your AWS RDS database on startup. Make a test prediction in the UI and refresh the **Prediction History** tab to confirm records persist in RDS.

---

## 8. Updating After Code Changes
```bash
cd ~/model_comparation_for_perdiction
git pull origin main
docker compose up -d --build
```
