## 📌 Overview

This document explains the backend design for a **Pizza Menu API** system that is:
- ⚡ Ultra-fast for reads
- 🔄 Real-time sync for updates
- 📊 Analytics and reporting ready
- ☁️ Cloud-native and future-proof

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

## 🏗️ High-Level Architecture

| Layer              | Technology                        | Purpose                                         |
|-------------------|------------------------------------|-------------------------------------------------|
| API Gateway        | GCP API Gateway / Apigee           | Securely routes incoming traffic                |
| API Layer          | Spring Boot (Reactive WebFlux)     | Handles async REST endpoints efficiently        |
| Authentication     | Firebase Auth / IAP                | Secures public & admin APIs with JWT           |
| Caching Layer      | Redis (GCP Memorystore)            | Ultra-fast in-memory access for menu data       |
| Realtime DB   | Firestore (NoSQL)                  | Real-time document store with flexible schema   |
| RDBMS Layere | PostgreSQL (Cloud SQL)             | Structured storage for analytics and reporting  |
| Messaging Bus      | GCP Pub/Sub / Kafka                | Async syncing between Firestore → PostgreSQL    |
| Monitoring         | Cloud Monitoring + Logging         | Tracks health, performance, and alerts          |
| Deployment         | Cloud Run or GKE                   | Scalable, containerized microservices           |

---

## 🔄 Data Flow

### 👥 Customer (`GET /menu`)
```
1. User hits API Gateway → API Layer.
2. Check Redis cache:
   → HIT: return menu.
   → MISS: fetch from Firestore → store in Redis → return.
```

### 🛠️ Admin (`POST`, `PUT`, `DELETE`)
```
1. Admin hits API Gateway → API Layer.
2. Firestore updated.
3. Firestore emits change to Pub/Sub.
4. Consumer updates PostgreSQL.
5. Redis invalidated for changed data.
```

---

## 🧠 Key Decisions & Justifications

| Component      | Reason                                                                 |
|----------------|------------------------------------------------------------------------|
| Firestore      | Real-time sync, scalable, NoSQL fit for nested menu structures         |
| Redis          | Super low-latency for frequent reads                                   |
| PostgreSQL     | Structured analytics, joins, SQL-friendly tools                        |
| WebFlux        | Non-blocking model for scalable API traffic                            |
| Pub/Sub        | Decouples write path from reporting syncs                              |
| Cloud Run/GKE  | Auto-scalable, container-native deployment                             |

---

## 🔁 Sync Strategy: Firestore ↔ PostgreSQL

| Type        | Description                                      |
|-------------|--------------------------------------------------|
| Real-time   | Event-based sync via Pub/Sub                     |
| Batch       | Scheduled syncs using Cloud Scheduler            |
| Snapshot    | Store versioned menu states for historical data  |

---

## 🚀 Redis Caching Strategy

- For high-frequency endpoints:
  - Home screen
  - Popular/trending items
  - Offers of the day

→ Significantly reduces Firestore and DB load.

---

## 🔍 Monitoring & Observability

| Metric                  | Tool                  | Alert Condition                         |
|-------------------------|-----------------------|------------------------------------------|
| Redis cache miss rate   | Cloud Monitoring      | > 20% misses                             |
| Firestore read latency  | Cloud Trace           | > 500 ms                                 |
| Pub/Sub backlog size    | Cloud Monitoring      | > 100 unprocessed messages               |
| PostgreSQL sync failure | Custom Logs + Alerts  | Any failure                              |
| API error rate          | Cloud Monitoring      | > 5% errors in 5 minutes                 |

---

## 🔮 Future-Readiness & Extensions

| Feature                | Strategy                                                      |
|------------------------|---------------------------------------------------------------|
| Multi-zone pricing     | Add `zonePrices` field in Firestore documents                 |
| Multi-language support | Localized labels inside item JSON                            |
| Menu versioning        | Use version field + soft deletes                             |
| Reports/Dashboards     | Use PostgreSQL or export to BigQuery                         |
| Scheduled maintenance  | Cloud Scheduler + Pub/Sub                                     |

---

## 📡 Sample APIs

```http
GET /menu
GET /menu/{id}
POST /menu
PUT /menu/{id}
DELETE /menu/{id}
```

- Reads: Redis → Firestore fallback
- Writes: Firestore → Pub/Sub → PostgreSQL + Redis invalidation

---

## 🧩 Technology Choices Comparison

| Option              | Chosen | Reason                                                   |
|---------------------|--------|----------------------------------------------------------|
| GraphQL             | ❌      | Overhead for simple read-heavy use case                 |
| Spring MVC          | ❌      | Blocking, less scalable                                 |
| Firebase Realtime DB| ❌      | Less mature compared to Firestore                       |
| Only PostgreSQL     | ❌      | Slower for real-time reads, less schema flexibility     |
| Firestore + Redis   | ✅      | Real-time reads + performance                           |
| PostgreSQL          | ✅      | Reporting and analytics                                 |

---

## 🧠 Why Firestore?

| Benefit                      | Why It Matters                                          |
|------------------------------|----------------------------------------------------------|
| NoSQL document format        | Menu → Category → Item structure fits naturally         |
| Real-time sync               | Immediate UI updates post admin edits                   |
| Serverless auto-scaling      | Handles usage spikes automatically                      |
| Mobile SDK support           | Great performance on client-side apps                   |

---

## 🏦 Why PostgreSQL?

| Benefit                        | Use Case                                               |
|--------------------------------|---------------------------------------------------------|
| Structured schema              | Orders, users, reporting tables                        |
| SQL joins                      | Menu → Orders → Customers                              |
| BI friendly                    | Easy Power BI / Metabase / BigQuery integration         |
| Long-term storage              | Analytics and versioned snapshots                      |

---

## 🧾 Real-World Inspiration

| Company        | Backend Stack                        | Insight                                       |
|----------------|--------------------------------------|-----------------------------------------------|
| Zomato         | PostgreSQL + Redis                   | SQL-based system with Redis cache             |
| Swiggy         | PostgreSQL + Kafka + Redis           | Heavy on async & fast reads                   |
| Dunzo          | Firestore + Redis                    | Real-time updates with document store         |
| Delivery Hero  | MySQL + Redis + Kafka                | Event-based architecture                      |

✅ We combine **Firestore + Redis** for speed and **PostgreSQL** for analytics, much like top food-tech companies.

---

## ✅ Final Verdict

| Use Case                     | Recommended Stack               |
|------------------------------|---------------------------------|
| Read-heavy menu API          | Firestore + Redis               |
| Admin menu updates           | Firestore                       |
| Transactional orders/users   | PostgreSQL                      |
| Analytics + Reports          | PostgreSQL + BigQuery (future)  |
| Scalable cloud infra         | Cloud Run + GCP-native services |

![ChatGPT Image Apr 10, 2025, 07_02_50 PM](https://github.com/user-attachments/assets/cab1ecce-f3fe-4194-a2e1-9734db7fee87)


📌 **This hybrid design balances flexibility, performance, and future scalability.**
