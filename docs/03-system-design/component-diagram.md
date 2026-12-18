# Sơ Đồ Thành Phần (Component Diagram)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart LR
    subgraph Frontend ["React 19 + Vite 8"]
        UI_CUS[Customer Pages]
        UI_ADM[Admin Pages]
        UI_EMP[Employee QR Pages]
        API_CLI[Axios apiClient.js]
        UI_CUS --> API_CLI
        UI_ADM --> API_CLI
        UI_EMP --> API_CLI
    end

    subgraph Backend ["Spring Boot 3.3.5 Services"]
        GW[API Gateway]
        AUTH[Auth Service]
        USER[User Service]
        MOV[Movie Service]
        FOOD[Food Service]
        BOOK[Booking Service]
        PAY[Payment Service]
    end

    API_CLI -->|HTTP/REST + JWT| GW
    GW --> AUTH
    GW --> USER
    GW --> MOV
    GW --> FOOD
    GW --> BOOK
    GW --> PAY
```
