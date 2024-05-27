# Diagram Generation

```mermaid
flowchart TB
    A[Big directory \n of JSON files] -->|aggregate files| B{{data loading \n process}}
    B -->|write to database| C[MariaDB \n SQL database]
    C -->|returns \n data| D[GraphQL server]
    D -->|resolves \n request| C
    D --> |returns \n data| E[Web server \n with d3.js]
    E --> |queries| D
```

<!-- previous diagram, do not delete
![](http://i.imgur.com/kEWS4Ft.png) --/>