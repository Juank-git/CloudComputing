# ☁️ Cloud Computing Projects

> A curated collection of hands-on projects exploring core Cloud Computing concepts, including infrastructure provisioning, containerization, microservices architecture, and distributed systems.

---

## 📌 About This Repository

This repository contains practical projects developed as part of a **Cloud Computing** curriculum. Each project demonstrates real-world application of cloud and DevOps principles, emphasizing automation, scalability, and service-oriented design.

**Key areas covered:**
- 🏗️ Infrastructure as Code (IaC) with Vagrant
- 🐳 Containerization with Docker & Docker Compose
- 🔧 Microservices architecture
- 🌐 RESTful API design with Python Flask
- 🗄️ Database provisioning and management

---

## 🗂️ Projects

### 1. [Microservices E-Commerce App](./aprovisionamiento_app)

A full-stack online store built on a **microservices architecture**, automatically provisioned on a virtual machine using Vagrant and orchestrated with Docker Compose.

**Highlights:**
- Auto-provisioned Ubuntu 22.04 VM via Vagrant
- 4 independent Flask microservices: `frontend`, `users`, `products`, `orders`
- MySQL database initialized with seed data
- Inter-service communication via REST
- Inventory management with automatic stock updates on order creation/deletion

**Tech stack:** `Vagrant` `Docker` `Docker Compose` `Python` `Flask` `MySQL` `REST API`

---

## 🛠️ Technologies Used

| Category               | Tools & Frameworks                          |
|------------------------|---------------------------------------------|
| Virtualization         | Vagrant, VirtualBox                         |
| Containerization       | Docker, Docker Compose                      |
| Backend                | Python, Flask, Flask-SQLAlchemy, Flask-CORS |
| Database               | MySQL 8.0                                   |
| Infrastructure as Code | Vagrantfile, Shell scripting                |

---

## 🚀 Getting Started

Each project contains its own `README.md` with detailed setup instructions. In general, projects in this repository require:

- [Vagrant](https://www.vagrantup.com/downloads)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Docker](https://www.docker.com/get-started) *(installed automatically inside the VM)*

---

## 👤 Author

**Juan Moreno**
- 📧 Open to collaborations and opportunities
- 🔗 [GitHub](https://github.com/Juank-git)

---

<div align="center">
  <sub>Built with ☁️ and curiosity — part of an ongoing Cloud Computing learning journey.</sub>
</div>
