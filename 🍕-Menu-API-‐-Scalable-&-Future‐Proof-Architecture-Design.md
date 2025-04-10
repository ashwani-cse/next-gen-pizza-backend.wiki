## 📌 Overview

This document explains the backend design for the **Menu API** of a Pizza Ordering System. The design focuses on:

- Ultra-fast **read performance**
- **Ease of update** from admin side
- Future readiness for **reporting**, **analytics**, and **scale**
- Cloud-native and cost-efficient choices

---

## 🎯 Goals

| Objective                      | Description                                   |
|-------------------------------|-----------------------------------------------|
| Fast Menu Access              | Optimized read latency for mobile/web clients |
| Scalable Design               | Auto-scale with traffic using GCP             |
| Real-Time Sync                | Menu updates reflected instantly              |
| Reporting and Data Analytics  | Future support for dashboards, insights       |
| Clean Layered Architecture    | Separation of concern and maintainability     |

---

## 🏗️ Architecture Components

| Layer             | Technology                        | Purpose                                       |
|------------------|------------------------------------|-----------------------------------------------|
| **API Layer**     | Spring Boot (Reactive/REST)       | Expose endpoints: `GET /menu`, `GET /menu/{id}` |
| **Cache Layer**   | Redis (GCP MemoryStore)            | Caches frequent reads for superfast response   |
| **Realtime DB**   | Firestore (NoSQL)                  | Store and sync live menu data                 |
| **RDBMS Layer**   | PostgreSQL (Cloud SQL)             | Structured data storage for reporting/joins   |
| **Messaging**     | GCP Pub/Sub / Kafka (optional)     | Async sync between Firestore → PostgreSQL     |
| **Deployment**    | Cloud Run or GKE                   | Containerized, scalable infra                 |
| **Auth**          | Firebase Auth / Identity-Aware Proxy | Secure API access                          |
| **Monitoring**    | Cloud Monitoring + Logging         | Track performance and errors                  |

---

## 🧠 Why Firestore for Menu Reads?

| Reason                                | Benefit                                                  |
|--------------------------------------|-----------------------------------------------------------|
| NoSQL, document-based                 | Natural fit for `menu`, `category`, `items` hierarchy     |
| Real-time sync                        | Changes reflect instantly in user apps                    |
| Mobile-optimized                      | Lightweight SDKs for fast fetches                         |
| Serverless scaling                    | Handles any spike in menu requests automatically          |

Firestore works as the **primary read store** for serving the current menu to users.

---

## 🏦 Why PostgreSQL for Analytics?

| Reason                                | Benefit                                                  |
|--------------------------------------|-----------------------------------------------------------|
| Structured schema                    | Ideal for relational data (orders, users, menu snapshots) |
| Supports SQL joins                   | Easily connect menu → orders → customers                  |
| Reporting tools friendly             | Connects with BI tools like Metabase, Power BI, etc.      |
| Future ETL/BigQuery compatibility    | Easy to push to warehouse systems                         |

PostgreSQL is the **source of truth** for structured, long-term data and analytics.

---

## 🔁 Syncing Firestore and PostgreSQL

| Type            | Description                                      |
|-----------------|--------------------------------------------------|
| Real-time       | GCP Pub/Sub or Kafka triggers on menu updates    |
| Batch           | Scheduled job to sync Firestore → PostgreSQL     |
| Event snapshot  | Store versioned menu data for reporting          |

This hybrid approach allows flexibility: fast user reads + analytics readiness.

---

## 🚀 Redis Caching

Used for high-frequency, non-changing items like:
- Home page menu
- Daily offers
- Trending items

👉 Reduces Firestore and DB hits significantly.

---

## 📡 API Design Example (Spring Boot)

```http
GET /menu
GET /menu/{id}
```

- Data fetched from Redis → fallback to Firestore
- Admin updates go to Firestore → synced to PostgreSQL for persistence

---

## 🔮 Future Extensions

| Use Case                  | How We Handle                              |
|---------------------------|--------------------------------------------|
| Sales reports             | Query PostgreSQL tables                    |
| Monthly menu performance  | Store menu snapshots per day/week          |
| Top trending items        | Analytics on order table joins             |
| Export to BigQuery        | PostgreSQL → BigQuery (via Dataflow/ETL)   |

---

## 📌 Summary

| Area                      | Tool/Tech           | Justification                            |
|---------------------------|---------------------|-------------------------------------------|
| Fast menu reads           | Firestore + Redis   | Fast, scalable, and mobile-friendly       |
| Admin updates             | Firestore           | Realtime sync with low write latency      |
| Reporting & analytics     | PostgreSQL          | SQL-friendly, BI-ready                    |
| Scalable infra            | Cloud Run / GKE     | Auto-scale, modern containerized backend  |
| Security                  | Firebase Auth/IAP   | Secures APIs with minimal effort          |

---

## 🧩 Why Most Companies Use PostgreSQL

- Firestore is great for frontend/mobile-first designs
- But mature apps (like Zomato, Swiggy) need:
  - Relational joins (menu ↔ orders ↔ restaurant)
  - Full analytics pipelines (ETL → DWH)
  - ACID guarantees for payments/orders
- Hence, they rely heavily on PostgreSQL (or MySQL) as the core system
- They may still use Redis + Firestore for specific parts like:
  - Real-time availability
  - Item personalization
  - Inventory cache

---

## ✅ Final Verdict

| Use Case                     | Best Choice         |
|------------------------------|---------------------|
| Read-heavy Menu API          | **Firestore + Redis** |
| Transactional orders, users  | **PostgreSQL**        |
| Future data engineering      | **PostgreSQL + BigQuery** |
| MVP speed                    | Firestore            |
| Cloud-native scale           | Cloud Run + Firestore |

---


This design gives the best of both worlds: speed + structure, flexibility + future-readiness.
