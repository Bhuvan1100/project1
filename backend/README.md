# Marketplace Backend (Microservices Architecture)

This folder contains all backend services for the marketplace project.  
The backend is **fully modular and scalable**, using multiple microservices.

---

## 🏗 Architecture Overview

The backend contains the following services:

- **User Service** – Authentication, roles, profiles  
- **Product Service** – Product creation, listing  
- **Search Service** – Search index + keyword matching  
- **Cart Service** – Cart operations  
- **API Gateway** – Unified entrypoint  
- **Notification Worker** (optional) – BullMQ + Redis  

All services run individually but communicate through the API Gateway.

---

## 🚀 Tech Stack

- **Node.js + Express**
- **MongoDB** (via Mongoose or Prisma)
- **Redis** (caching + queues)
- **BullMQ** (background jobs)
- **Firebase Auth** (token verification)
- **JWT** (internal auth)
- **Docker** (service containerization)

---

## 📂 Folder Structure

