# POST NEWS
* Only for Logged User
* 'Return String'
```mermaid
sequenceDiagram
    User->>PyNewsServer : POST News
    PyNewsServer-->>DataBase : Save  News
    DataBase-->>PyNewsServer: Return Saved News
    PyNewsServer->>User: Return mensage Success
```


# GET NEWS
* Only for Logged User
* 'Return List News' can be an empty list []
```mermaid
sequenceDiagram
    User->>PyNewsServer : GET News
    PyNewsServer-->>DataBase : GET filtered News by user_id and query params
    DataBase-->>PyNewsServer: Return List News
    PyNewsServer->>User: Return List News
```

***
# POST Like
* Only for Logged User
* 'Return Total Likes' or not found News
```mermaid
sequenceDiagram
    User->>PyNewsServer : POST Like
    PyNewsServer-->>DataBase : UPDATE filtered News by user_id and news_id
    DataBase-->>PyNewsServer: Return Updated News
    PyNewsServer->>User: Return Total Likes
    PyNewsServer->>User: Return News Not Found
```