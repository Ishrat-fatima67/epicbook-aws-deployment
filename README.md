# EpicBook Web App – AWS Deployment (EC2 + RDS MySQL)

Deployment of the **EpicBook** full-stack web application on AWS using an Ubuntu EC2 instance (frontend + backend, served via Nginx) and a managed **Amazon RDS MySQL** database, inside a custom VPC with public/private subnets and secured networking.

---

## 🌐 Live Application

- **Public IP / DNS:** `http://<EC2_PUBLIC_IP>` (replace with your instance's public IP or DNS)
- **Status:** ✅ Working / ⚠️ Partially working (update as applicable)

---

## 📐 Architecture Overview

```
                ┌───────────────────────────── VPC: 10.0.0.0/16 ─────────────────────────────┐
                │                                                                              │
   Internet ────┼──► Internet Gateway                                                         │
                │        │                                                                    │
                │   ┌────▼────────────────────┐        ┌──────────────────────────────────┐  │
                │   │ Public Subnet 10.0.1.0/24│        │ Private Subnet 10.0.2.0/24        │  │
                │   │                          │        │                                    │  │
                │   │  EC2 (Ubuntu 20.04)      │  3306  │  RDS MySQL Instance                │  │
                │   │  - Nginx (port 80)       ├───────►│  (EpicBook database)               │  │
                │   │  - Node.js / Express API │        │                                    │  │
                │   │                          │        │                                    │  │
                │   └──────────────────────────┘        └────────────────────────────────────┘  │
                │                                                                              │
                └──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript (served via Nginx)
- **Backend:** Node.js + Express.js
- **Database:** MySQL (Amazon RDS)
- **Web Server / Reverse Proxy:** Nginx
- **Infrastructure:** AWS VPC, Subnets, IGW, Route Tables, Security Groups, EC2, RDS

---

## 📋 Prerequisites

- AWS account with access to EC2, RDS, and VPC services
- SSH key pair for EC2 access
- EpicBook source code (ZIP or GitHub repo) and SQL dump file

---

## 🚀 Deployment Steps

### 1. Network Infrastructure (VPC)

| Resource | Configuration |
|---|---|
| VPC | `10.0.0.0/16` |
| Public Subnet | `10.0.1.0/24` |
| Private Subnet | `10.0.2.0/24` |
| Internet Gateway | Attached to VPC, routed from public subnet |
| Route Table (Public) | `0.0.0.0/0 → IGW` |

**Security Groups**

- **EC2 Security Group**
  - Inbound: HTTP (80) from `0.0.0.0/0`
  - Inbound: SSH (22) from your IP (or `0.0.0.0/0` for testing)
- **RDS Security Group**
  - Inbound: MySQL (3306) from the EC2 Security Group only

---

### 2. Provision the EC2 Instance

1. Launch an **Ubuntu 20.04** EC2 instance in the public subnet, assign a public IP.
2. SSH into the instance:
   ```bash
   ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
   ```
3. Install dependencies:
   ```bash
   sudo apt update && sudo apt upgrade -y

   # Node.js & npm
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs

   # Nginx
   sudo apt install -y nginx

   # MySQL client
   sudo apt install -y mysql-client
   ```

---

### 3. Deploy the EpicBook Application

1. Upload/clone the application:
   ```bash
   git clone <repo-url> epicbook
   # or unzip the provided EpicBook.zip
   cd epicbook
   ```

2. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```

3. Configure environment variables (`.env`):
   ```env
   DB_HOST=<rds-endpoint>
   DB_USER=admin
   DB_PASSWORD=<your-password>
   DB_NAME=epicbook
   DB_PORT=3306
   PORT=3000
   ```

4. Start the backend (e.g., with `pm2` for persistence):
   ```bash
   sudo npm install -g pm2
   pm2 start server.js --name epicbook-backend
   pm2 startup
   pm2 save
   ```

5. Configure Nginx to serve the frontend and reverse proxy the API:
   ```nginx
   server {
       listen 80;
       server_name _;

       root /var/www/epicbook/frontend;
       index index.html;

       location / {
           try_files $uri $uri/ /index.html;
       }

       location /api/ {
           proxy_pass http://localhost:3000/;
           proxy_http_version 1.1;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```
   ```bash
   sudo cp -r frontend /var/www/epicbook/frontend
   sudo nginx -t
   sudo systemctl restart nginx
   ```

---

### 4. Setup Amazon RDS (MySQL)

1. Launch a **MySQL** RDS instance in the private subnet (no public access).
2. Connect from the EC2 instance and import the schema/data:
   ```bash
   mysql -h <rds-endpoint> -u admin -p < epicbook_dump.sql
   ```
3. Verify the backend's `.env` points to the correct RDS endpoint, credentials, and database name.

---

### 5. End-to-End Testing

| Test Case | Status | Notes |
|---|---|---|
| Main page loads | ✅ / ❌ | |
| Navigation (Home, Gallery, Products, Cart) | ✅ / ❌ | |
| Book covers / images display | ✅ / ❌ | |
| Product detail view | ✅ / ❌ | |
| Add to cart (dynamic update) | ✅ / ❌ | |
| Cart contents & totals | ✅ / ❌ | |
| Checkout & order confirmation (DB write) | ✅ / ❌ | |
| API connectivity & DB ops verified | ✅ / ❌ | |

---

## 📸 Screenshots

> Add screenshots in `/screenshots` and reference them below.

- VPC & Subnet architecture: `screenshots/vpc-architecture.png`
- EC2 instance configuration: `screenshots/ec2-config.png`
- RDS MySQL setup: `screenshots/rds-setup.png`
- Application — Home page: `screenshots/app-home.png`
- Application — Product details: `screenshots/app-product.png`
- Application — Cart: `screenshots/app-cart.png`
- Application — Checkout confirmation: `screenshots/app-checkout.png`

---

## ✅ What's Working

- [Describe working components, e.g., frontend, navigation, cart, checkout, DB persistence]

## ⚠️ Known Issues / Limitations

- [List anything not fully functional]

---

## 🧩 Challenges Faced & Solutions

| Challenge | Solution |
|---|---|
| Example: Backend couldn't connect to RDS | Updated RDS security group to allow inbound 3306 from EC2 SG |
| Example: Nginx 502 errors | Verified backend was running with `pm2` and corrected `proxy_pass` port |

---

## 📂 Repository Structure

```
epicbook/
├── frontend/        # HTML, CSS, JS static files
├── backend/         # Node.js + Express API
├── epicbook_dump.sql
└── README.md
```

---

## 📚 References

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Node.js Documentation](https://nodejs.org/en/docs/)
