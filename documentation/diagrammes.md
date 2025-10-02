# Diagrammes d'Architecture

## Architecture Générale du Gyroscops Compiler

```mermaid
graph TB
    A[Configuration YAML/JSON] --> B[Compiler Core]
    B --> C[Plugin System]
    C --> D[Flow Component Plugins]
    C --> E[API Client Plugins]
    
    D --> F[CSV Plugin]
    D --> G[JSON Plugin]
    D --> H[Spreadsheet Plugin]
    D --> I[SQL Plugin]
    
    E --> J[Akeneo Plugin]
    E --> K[Shopify Plugin]
    E --> L[Sylius Plugin]
    E --> M[PrestaShop Plugin]
    
    B --> N[Code Generation]
    N --> O[Generated PHP Code]
    O --> P[ETL Pipeline Execution]
    
    B --> Q[Runtime Environment]
    Q --> R[Pipeline Runtime]
    Q --> S[API Runtime]
    Q --> T[HttpHook Runtime]
    Q --> U[Workflow Runtime]
```

## Pattern Flow Component

```mermaid
graph TD
    A[Configuration YAML] --> B[Plugin Service]
    B --> C[Configuration Schema]
    C --> D[Factory]
    D --> E[Builder]
    E --> F[Flow Library]
    F --> G[Generated PHP Code]
    
    H[Flow Library] --> F
    I[php-etl/csv-flow] --> H
    J[php-etl/sql-flow] --> H
    K[php-etl/spreadsheet-flow] --> H
```

## Pattern API Client

```mermaid
graph TD
    A[Configuration YAML] --> B[Plugin Service]
    B --> C[Configuration Schema]
    C --> D[Client Factory]
    D --> E[Client Builder]
    E --> F[API Client]
    F --> G[API Integration]
    G --> H[Generated PHP Code]
    
    C --> I[Extractor Factory]
    I --> J[Extractor Builder]
    J --> K[API Extractor]
    K --> F
    
    C --> L[Loader Factory]
    L --> M[Loader Builder]
    M --> N[API Loader]
    N --> F
```

## Flux de Traitement des Données

```mermaid
sequenceDiagram
    participant U as User
    participant C as Compiler
    participant P as Plugin
    participant F as Flow/API
    participant R as Runtime
    
    U->>C: Configuration YAML
    C->>P: Validate Configuration
    P->>C: Configuration Valid
    C->>P: Compile Plugin
    P->>F: Create Flow/API Client
    F->>P: Client Ready
    P->>C: Generated Code
    C->>R: Deploy Pipeline
    R->>F: Execute ETL
    F->>R: Data Processed
    R->>U: Results
```

## Architecture des Plugins

```mermaid
graph TB
    subgraph "Plugin Structure"
        A[Service.php] --> B[Configuration.php]
        B --> C[Configuration/]
        C --> D[Client.php]
        C --> E[Extractor.php]
        C --> F[Loader.php]
        
        A --> G[Factory/]
        G --> H[Client.php]
        G --> I[Extractor.php]
        G --> J[Loader.php]
        
        A --> K[Builder/]
        K --> L[Client.php]
        K --> M[Extractor.php]
        K --> N[Loader.php]
        
        A --> O[Repository/]
        O --> P[Client.php]
        O --> Q[Extractor.php]
        O --> R[Loader.php]
    end
```

## Comparaison des Patterns

```mermaid
graph LR
    subgraph "Flow Component Pattern"
        A1[Simple Config] --> B1[Flow Library]
        B1 --> C1[Generated Code]
        D1[Fast Development] --> A1
        E1[Low Maintenance] --> A1
        F1[High Performance] --> A1
    end
    
    subgraph "API Client Pattern"
        A2[Complex Config] --> B2[API Client]
        B2 --> C2[Generated Code]
        D2[Full Control] --> A2
        E2[High Maintenance] --> A2
        F2[Custom Features] --> A2
    end
```

## Cycle de Vie d'un Plugin

```mermaid
graph TD
    A[Analyze Requirements] --> B{Choose Pattern}
    B -->|File Format| C[Flow Component]
    B -->|API Integration| D[API Client]
    
    C --> E[Define Configuration]
    D --> E
    E --> F[Implement Service]
    F --> G[Create Factories]
    G --> H[Implement Builders]
    H --> I[Create Repositories]
    I --> J[Write Tests]
    J --> K[Documentation]
    K --> L[Code Review]
    L --> M[Deployment]
    M --> N[Monitoring]
    N --> O[Maintenance]
```

## Gestion des Erreurs

```mermaid
graph TD
    A[Configuration Error] --> B[Validation Layer]
    B --> C{Error Type}
    C -->|Schema Error| D[Configuration Exception]
    C -->|Plugin Error| E[Plugin Exception]
    C -->|Runtime Error| F[Runtime Exception]
    
    D --> G[User Message]
    E --> G
    F --> G
    
    G --> H[Error Logging]
    H --> I[Monitoring System]
    I --> J[Alert System]
```

## Performance et Monitoring

```mermaid
graph TB
    A[ETL Pipeline] --> B[Performance Metrics]
    B --> C[Execution Time]
    B --> D[Memory Usage]
    B --> E[Data Throughput]
    
    A --> F[Error Tracking]
    F --> G[Error Rate]
    F --> H[Error Types]
    F --> I[Error Frequency]
    
    A --> J[Resource Usage]
    J --> K[CPU Usage]
    J --> L[Memory Usage]
    J --> M[Network Usage]
    
    B --> N[Monitoring Dashboard]
    F --> N
    J --> N
```

## Évolutivité du Système

```mermaid
graph TB
    A[Current System] --> B[Plugin Extensions]
    B --> C[New Flow Plugins]
    B --> D[New API Plugins]
    
    A --> E[Architecture Evolution]
    E --> F[Microservices]
    E --> G[Cloud Native]
    E --> H[Containerization]
    
    A --> I[Performance Optimization]
    I --> J[Caching]
    I --> K[Parallel Processing]
    I --> L[Resource Optimization]
    
    A --> M[Feature Extensions]
    M --> N[Webhooks]
    M --> O[Real-time Processing]
    M --> P[Advanced Monitoring]
```
