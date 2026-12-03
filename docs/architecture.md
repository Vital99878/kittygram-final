# Архитектура Kittygram

[Схемы развёртывания и CI/CD с планом повторения (PDF)](architecture/Kittygram-architecture.pdf)

```mermaid
flowchart TD
    U["Браузер"] -->|"HTTP :8088"| G["Nginx · gateway"]
    G -->|"/api/ и /admin/"| B["Django · backend"]
    B --> P["PostgreSQL"]
    P --> DB[("Volume: pg_data")]
    B -->|"Сохраняет фото"| M[("Volume: media")]
    G -->|"Читает фото"| M
    B -->|"collectstatic"| S[("Volume: static")]
    F["React · frontend"] -->|"Копирует сборку"| S
    G -->|"Отдаёт HTML, JS, CSS"| S
```
