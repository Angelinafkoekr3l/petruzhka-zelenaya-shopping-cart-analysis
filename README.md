flowchart TD
    A[Mobile App] -->|register device_token| B[Backend API]

    B --> C[User Service]
    C -->|store device_token| D[(User DB)]

    E[Business Services]
    E --> E1[Cart Service]
    E --> E2[Order Service]
    E --> E3[Marketing Service]

    E1 -->|event: cart_inactive| F[Message Broker]
    E2 -->|event: order_cancelled| F
    E3 -->|event: promo_campaign| F

    F --> G[Notification Service]

    G -->|build push message| H[Push Provider]
    H --> H1[Firebase Cloud Messaging]
    H --> H2[Apple Push Notification Service]

    H1 --> A
    H2 --> A

