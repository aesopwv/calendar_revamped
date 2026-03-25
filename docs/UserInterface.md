# User Interface

## User journey
```mermaid
graph TD
    A[Login] --> B[Sign up]
    B --> A
    A --> C[Calendar monthly view]
    C <--> D[Day view]
    C <--> E[Year view]
    C <--> F[Week view]
    C <--> G[Decade view]
```