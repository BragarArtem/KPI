```mermaid
flowchart TB
    subgraph Система["Система"]
        subgraph Presentation["шар Presentation"]
            A[UI]
        end
        subgraph API["шар API"]
            B[API]
            C[PaymentWebhookController]
        end
        subgraph Services["шар Services"]
            D[RecipeFilter]
            E[PaymentService]
        end
        subgraph DataAccess["шар Data Access"]
            F[RecipeRepository]
        end
        subgraph DataBase["Шар БД"]
            G[БД]
        end
    end
    subgraph External["external"]
        H[Платіжний сервіс]
    end
```