# Installation & Deployment Guide

## 1. Overview
This guide provides step-by-step instructions for **setting up, configuring, and deploying** the Translation Management System.
The system runs on **Flask, MySQL, and HTMX**, and is containerized using **Docker** with **Gunicorn and Nginx**.

## 2. System Requirements

### **Minimum Requirements**
- **Operating System:** Linux (Ubuntu 20.04+ recommended) / macOS / Windows (WSL recommended)
- **Python:** 3.9+
- **MySQL:** 8.0+ (or compatible version)
- **Docker:** Latest version (for deployment)
- **Node.js:** Latest LTS (if using Tailwind CSS)
- **Other:** `pip`, `venv`, and `make` (for development setup)

## 3. Development Setup

### **3.1 Clone the Repository**

```sh
git clone https://github.com/funiber-edtech/translation-manager/translation-management.git
cd translation-management
```

### **3.2 Create and Activate a Virtual Environment**

```sh
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate      # Windows
```

### **3.3 Install Dependencies**

```sh
pip install -r requirements.txt
```

### **3.4 Configure Environment Variables**
Create a `.env` file and define the required variables:

```ini
FLASK_ENV=development
SECRET_KEY=your-secret-key
DATABASE_URL=mysql+pymysql://user:password@localhost/translation_db
```

### **3.5 Set Up the Database**
Run the following commands to initialize MySQL and create the database:

```sh
mysql -u root -p -e "CREATE DATABASE translation_db;"
flask db upgrade
```

### **3.6 Run the Development Server**

```sh
flask run
```

By default, the app runs on [http://127.0.0.1:5000/](http://127.0.0.1:5000/).

## 4. Deployment (Docker + Nginx)

### **4.1 Build and Run the Docker Containers**

```sh
docker-compose up --build -d
```

### **4.2 Verify Running Containers**

```sh
docker ps
```

### **4.3 Database Migrations**
After deployment, apply database migrations:

```sh
docker exec -it translation_app flask db upgrade
```

### **4.4 Access the Application**
Once deployed, the app will be accessible at:

```sh
http://your-server-ip/
```

## 5. Updating the Application

### **5.1 Pull the Latest Changes**

```sh
git pull origin main
```

### **5.2 Restart the Containers**

```sh
docker-compose up --build -d
```

### **5.3 Apply Database Migrations (If Needed)**

```sh
docker exec -it translation_app flask db upgrade
```

## 6. Troubleshooting

### **6.1 Database Connection Issues**
Ensure MySQL is running and accessible:

```sh
mysql -u user -p -h localhost -e "SHOW DATABASES;"
```

### **6.2 Flask Application Fails to Start**
Check for missing environment variables:

```sh
env | grep FLASK_ENV
```

### **6.3 Docker Containers Not Running**
Restart the containers:

```sh
docker-compose down && docker-compose up -d
```

## 7. Next Steps
This guide provides the essential setup and deployment process.