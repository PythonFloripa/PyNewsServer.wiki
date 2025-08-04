# Logged User

```mermaid
sequenceDiagram
    User->>PyNewsServer : GET News
    PyNewsServer-->>DataBase : GET filtered Newsby user_id and query params
    DataBase-->>PyNewsServer: Return List News
    PyNewsServer->>User: Return List News
```