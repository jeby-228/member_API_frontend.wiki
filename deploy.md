```mermaid
---
config:
  theme: neo
---
flowchart TB
    A["git push"] --> B{"branch type"}
    B -- main branch --> C["deploy to<br>Production"]
    B -- other branches --> D["open Pull Request"]
    D --> E["auto deploy to test environment<br>Preview"]
    C --> F["production environment online"]
    E --> G["preview test environment online"]
```