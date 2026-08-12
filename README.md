# silgo-devops-project
A minimalist e-commerce storefront for handcrafted resin art jewelry and custom accessories, containerized with Docker and orchestrated via Kubernetes
# 💍 SILGO - Minimalist Jewelry & Accessories Storefront

A modern, elegant e-commerce storefront web application designed for showcasing and selling handcrafted resin art jewelry, custom keychains, and beaded bags. 

## 🚀 DevOps & CI/CD Pipeline Integration
This project goes beyond just frontend design—it incorporates a complete DevOps and cloud-native deployment workflow:
* **CI/CD Automation:** Automated builds and deployments managed via **Jenkins** (`Jenkinsfile`).
* **Containerization:** Packaged efficiently using a custom **`Dockerfile`** and **Docker Compose**.
* **Orchestration:** Deployed on a **Kubernetes** cluster utilizing Persistent Volumes (`pv.yaml`, `pvc.yaml`), Deployments, and Services.
* **Traffic Routing:** Managed securely via an **NGINX Reverse Proxy** server configuration.

---

## 🛠️ Tech Stack & Tools
* **Frontend:** HTML5, CSS3, JavaScript (Responsive E-commerce UI)
* **Assets:** Handcrafted Resin Art Jewelry & Beaded Bag product imagery
* **Automation:** Jenkins (`Jenkinsfile`)
* **Containerization:** Docker & Docker Compose
* **Orchestration:** Kubernetes (K8s)

---

## 📂 Project Structure & Files

```text
silgo/
│
├── index.html          # Main storefront homepage interface
├── assets/             # Product images and styling components
├── Dockerfile          # Instructions to containerize the web application
├── docker-compose.yml  # Multi-container setup for local environment
├── Jenkinsfile         # Automated CI/CD pipeline script
└── k8s/                # Kubernetes infrastructure manifests
    ├── deployment.yaml # Pod replicas and container configurations
    ├── service.yaml    # NodePort service exposure
    ├── pv.yaml         # Persistent Volume setup
    └── pvc.yaml        # Persistent Volume Claim configuration
