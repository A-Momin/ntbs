### Software Design

-   <details><summary style="font-size:25px;color:Orange">Application Design Architectures</summary>

    -   <details><summary style="font-size:22px;color:Tomato">Monolithic Architecture</summary>

        **Monolithic Architecture** is a software design approach where an application is built as a single, unified unit. All components, such as the user interface, business logic, and data access, are tightly integrated and operate together in one codebase and deployment package.

        A **Monolithic Architecture** refers to an application that is built as a single, indivisible unit. All components of the application, such as the user interface (UI), business logic, and database access, are packaged and deployed together.

        #### Characteristics:

        -   **Single Codebase**: All the functionality resides in a single codebase and is deployed as one cohesive unit.
        -   **Tight Coupling**: Different components (UI, logic, database, etc.) are tightly coupled.
        -   **Single Deployment**: You deploy the entire application as one package. Any change requires redeploying the whole system.
        -   **Shared Database**: Typically, a monolithic system uses a single, shared database.

        #### Advantages:

        -   **Simplicity**: Easy to develop and deploy as it’s a single unit.
        -   **Performance**: Monolithic systems can perform well because everything runs in the same process.
        -   **Fewer Cross-cutting Concerns**: Tools and libraries for security, logging, etc., can be easily integrated since there’s one shared codebase.

        #### Disadvantages:

        -   **Scalability**: Scaling a monolithic application means scaling the entire application, even if only a small part of the system needs more resources.
        -   **Limited Flexibility**: Changes in one part of the system can affect other parts, making it difficult to modify or update features.
        -   **Slow Development and Deployment**: As the system grows, building, testing, and deploying the application becomes more complex and time-consuming.

        #### Use Cases:

        -   Suitable for small applications with limited complexity.
        -   Early stages of startups or applications with well-defined, simple features.

        </details>

    -   <details><summary style="font-size:22px;color:Tomato">Multi-Tier Architecture</summary>

        **Multi-tier Architecture** (also called N-tier Architecture) is a software design approach where an application is divided into separate layers (tiers), each responsible for a specific function. The most common tiers are the `presentation layer` (UI), the `application logic layer` (business logic), and the `data layer` (database). These tiers are physically or logically separated and communicate with each other.

        In **Multi-tier Architecture** (or **N-tier Architecture**), the application is divided into several distinct layers (tiers), each responsible for a specific function. The separation of concerns between these layers enhances maintainability, scalability, and flexibility. Here are the main and critical components of multi-tier architecture:

        #### Components of Multi-tier Architecture

        1. **Presentation Tier (UI Layer)**

            - This is the topmost layer responsible for interacting with users.
            - Displays data to users and collects input through graphical interfaces (web, desktop, or mobile UI).

        2. **Application Tier (Logic/Business Layer)**

            - Contains the core business logic that processes requests, enforces rules, and performs computations.
            - Acts as the middle layer that handles operations requested by the presentation tier and accesses data from the data tier.

        3. **Data Tier (Database Layer)**
            - Manages data storage, retrieval, and updates.
            - Handles interactions with the database, ensuring that data is stored and retrieved efficiently and securely.

        #### Characteristics:

        -   **Layered Approach**: Each tier is physically or logically separated. Typical layers are the user interface, business logic, and data management.
        -   **Modular**: Each tier performs a specific function, allowing for better separation of concerns.
        -   **Client-Server Model**: Usually follows a client-server architecture where the client handles the presentation and interacts with the application server (which handles logic) and the database server (which handles data storage).

        #### Typical Layers:

        1. **Presentation Tier**: This is the user interface layer where users interact with the application. It sends user requests to the logic tier and presents the response.
        2. **Application Tier**: This layer contains the business logic of the application. It processes the data and enforces rules.
        3. **Data Tier**: This tier manages the data storage, usually in a database. It retrieves, stores, and updates the data as requested by the application tier.

        #### Advantages:

        -   **Separation of Concerns**: Each tier focuses on its specific responsibility, making the system more maintainable and easier to manage.
        -   **Scalability**: Each tier can be scaled independently based on its load. For example, the database layer can be scaled separately from the logic layer.
        -   **Maintainability**: It is easier to maintain and update individual tiers without affecting others.

        #### Disadvantages:

        -   **Performance Overhead**: Communication between tiers can introduce latency, making the system slower compared to monolithic architecture.
        -   **Complexity**: More moving parts (servers, connections, etc.) can increase the complexity of the system.
        -   **Deployment Complexity**: Managing the deployment of multiple layers requires more planning and resources.

        #### Use Cases:

        -   Web applications that require a clear separation of concerns.
        -   Enterprise-level applications where scalability and maintainability are important.

        </details>

    -   <details><summary style="font-size:22px;color:Tomato">Microservices Architecture</summary>

        > **Microservice Architecture** is a software design approach where an application is built as a collection of small, independent services, each responsible for a specific business function. These services operate autonomously, communicate through APIs (such as REST or messaging), and can be developed, deployed, and scaled independently of one another. This architecture promotes flexibility, scalability, and fault isolation. In **Microservices Architecture**, the application is divided into small, independent services, each responsible for a specific business capability. Each microservice operates as a separate process, and they communicate with each other via well-defined APIs (such as REST or messaging queues).

        #### Components of Microservice Architecture:

        1. **Services**:

            - **Independent Modules**: Each microservice is a self-contained, independent module responsible for a specific business function (e.g., user management, payment processing).
            - **Autonomous Deployment**: Each service can be developed, deployed, and scaled independently.

        2. **API Gateway**: Acts as a single entry point for clients to interact with various microservices. It handles routing, request aggregation, and can enforce security, rate limiting, and authentication.

        3. **Service Discovery**: A mechanism that allows microservices to find each other dynamically within the system, usually through a registry (e.g., Eureka, Consul). This ensures flexibility in scaling and changing services.

        4. **Load Balancer**: Distributes incoming requests across multiple instances of services to ensure even workload distribution and high availability.

        5. **Database Per Service**: Each microservice has its own dedicated database, ensuring data autonomy and avoiding direct data sharing between services.

        6. **Inter-Service Communication**: Microservices communicate with each other, usually via lightweight protocols such as HTTP/REST, gRPC, or messaging queues (e.g., Kafka, RabbitMQ) for asynchronous communication.

        7. **Centralized Configuration Management**: A system that manages configurations for microservices across environments (development, production) without embedding them in the services (e.g., Spring Cloud Config).

        8. **Logging and Monitoring**: Centralized logging (e.g., ELK stack) and monitoring (e.g., Prometheus, Grafana) to track service performance, detect failures, and analyze system health.

        9. **Containerization & Orchestration**: **Containers** (e.g., Docker) package microservices, and **orchestration tools** (e.g., Kubernetes) manage the deployment, scaling, and operation of these containers in a distributed environment.

        10. **Fault Tolerance**: Mechanisms like **circuit breakers** (e.g., Hystrix) and **retries** help maintain stability by isolating failing services and preventing cascading failures.

        #### Characteristics:

        -   **Loose Coupling**: Microservices are loosely coupled. Each service is independent of others, making the system highly modular.
        -   **Autonomous Deployment**: Each microservice can be developed, deployed, and scaled independently.
        -   **Technology Agnostic**: Each service can use different technologies, programming languages, and databases based on its needs.
        -   **Service Isolation**: Each microservice has its own data store, so there's no need for a shared database.

        #### Advantages:

        -   **Scalability**: You can scale individual services as needed, improving resource efficiency.
        -   **Flexibility**: Developers can choose different tools or languages for each service based on specific requirements.
        -   **Fault Isolation**: Failure in one microservice typically doesn’t bring down the entire system. Other services can continue running.
        -   **Agility**: Independent development and deployment of services enable faster iterations and continuous delivery.

        #### Disadvantages:

        -   **Complexity**: Managing multiple services, each with its own database and deployment, adds significant operational complexity.
        -   **Distributed Systems Issues**: Communication between services introduces challenges like network latency, load balancing, and fault tolerance.
        -   **Data Consistency**: Since each microservice manages its own database, ensuring consistency across services can be difficult.
        -   **Deployment Overhead**: Managing and deploying multiple microservices requires sophisticated DevOps practices like containerization, orchestration (e.g., Kubernetes), and automated CI/CD pipelines.

        #### Use Cases:

        -   Large, complex applications that require scalability, flexibility, and frequent updates.
        -   Organizations adopting continuous deployment practices and want the flexibility to update or change parts of the application independently.

        </details>

    #### Comparison Summary:

    | Feature               | Monolithic                  | Multi-tier                           | Microservices                                |
    | --------------------- | --------------------------- | ------------------------------------ | -------------------------------------------- |
    | **Modularity**        | Low                         | Medium                               | High                                         |
    | **Deployment**        | Single Unit                 | Multiple tiers but deployed together | Independent services                         |
    | **Scalability**       | Difficult                   | Moderate                             | High, each service is scalable independently |
    | **Development Speed** | Slower as app grows         | Moderate                             | Faster with independent teams                |
    | **Fault Isolation**   | Low                         | Moderate                             | High                                         |
    | **Technology Choice** | Limited to one stack        | May vary per tier                    | Freedom to use different stacks per service  |
    | **Maintenance**       | More difficult as app grows | Moderate complexity                  | Easier but requires robust infrastructure    |

    </details>

---

-   <details><summary style="font-size:25px;color:Orange">Diagrams Used in Software Engineering to Understand Data Flow</summary>

    > Software engineers use several kinds of diagrams to understand how data moves through a system. Some focus specifically on **data flow**, while others show data movement as part of broader system behavior, architecture, or interactions. Below is a practical list, with a small Mermaid example for each.

    1. **Data Flow Diagram (DFD)**: A **Data Flow Diagram** focuses directly on how data moves between **External entities**, **Processes**, **Data stores**, **Other processes**. DFDs are especially useful during requirements analysis and system design.

        ```mermaid
        flowchart LR
            User[User]
            Process[Process Order]
            DB[(Order Database)]
            Payment[Payment Gateway]

            User -->|Order details| Process
            Process -->|Store order| DB
            Process -->|Payment request| Payment
            Payment -->|Payment result| Process
            Process -->|Order confirmation| User
        ```

        -   **Best for:** Understanding data movement at a conceptual or logical level.

    2. **Context Diagram**: A **Context Diagram** is a high-level DFD that treats the entire application as a single process. It shows the system's boundary and the external systems or actors that exchange data with it.

        ```mermaid
        flowchart LR
            Customer[Customer]
            Admin[Administrator]
            Payment[Payment Service]
            Shipping[Shipping Service]

            System((E-Commerce System))

            Customer -->|Orders / customer data| System
            System -->|Order status| Customer

            Admin -->|Product updates| System
            System -->|Reports| Admin

            System -->|Payment request| Payment
            Payment -->|Payment result| System

            System -->|Shipping request| Shipping
            Shipping -->|Tracking information| System
        ```

        -   **Best for:** Quickly understanding system scope and external data exchanges.

    3. **Levelled DFD**: A large DFD can be decomposed into multiple levels. A **Level 0 DFD** breaks the system into major processes, while Level 1, Level 2, etc. progressively decompose those processes.

        ```mermaid
        flowchart LR
            Customer[Customer]
            P1[1. Manage Orders]
            P2[2. Process Payment]
            P3[3. Fulfill Order]
            Orders[(Orders)]
            Payments[(Payments)]

            Customer -->|Order| P1
            P1 -->|Order data| Orders
            P1 -->|Payment details| P2
            P2 -->|Payment record| Payments
            P2 -->|Payment confirmation| P1
            P1 -->|Approved order| P3
            P3 -->|Fulfillment status| Orders
            P3 -->|Status| Customer
        ```

        -   **Best for:** Moving from a high-level view into progressively more detailed data flows.

    4. **UML Activity Diagram**: A **UML Activity Diagram** models a workflow or business process. Although it is not exclusively a data-flow diagram, it can clearly show how data objects are produced, transformed, and consumed during a workflow.

        ```mermaid
        flowchart TD
            Start((Start))
            Receive[Receive Order]
            Validate[Validate Order]
            Data[/Order Data/]
            Decision{Valid?}
            Process[Process Payment]
            Receipt[/Payment Receipt/]
            Reject[Reject Order]
            End((End))

            Start --> Receive
            Receive --> Data
            Data --> Validate
            Validate --> Decision
            Decision -->|Yes| Process
            Process --> Receipt
            Receipt --> End
            Decision -->|No| Reject
            Reject --> End
        ```

        -   **Best for:** Understanding data as it moves through a business or application workflow.

    5. **UML Sequence Diagram**: A **Sequence Diagram** shows interactions between components over time. It is useful for understanding **who sends what data to whom, and in what order**.

        ```mermaid
        sequenceDiagram
            participant User
            participant App
            participant API
            participant DB
            participant Payment

            User->>App: Submit order
            App->>API: POST /orders
            API->>DB: Create order
            DB-->>API: Order ID
            API->>Payment: Charge payment
            Payment-->>API: Payment result
            API->>DB: Update order status
            API-->>App: Order confirmation
            App-->>User: Display confirmation
        ```

        -   **Best for:** Understanding data exchanges and request/response flows between components over time.

    6. **UML Communication Diagram**: A **Communication Diagram** (formerly called a Collaboration Diagram) emphasizes the relationships between objects/components and the messages exchanged between them.

        > It is similar to a sequence diagram, but the emphasis is on **connections and communication structure** rather than a vertical timeline.

        ```mermaid
        flowchart LR
            User[User]
            App[Web App]
            API[Order API]
            DB[(Order DB)]
            Payment[Payment Service]

            User -->|1: Submit order| App
            App -->|2: Create order| API
            API -->|3: Save order| DB
            API -->|4: Charge payment| Payment
            Payment -->|5: Payment result| API
            API -->|6: Confirmation| App
            App -->|7: Display result| User
        ```

        -   **Best for:** Understanding which components communicate and what messages/data they exchange.

    7. **UML State Machine Diagram**: A **State Machine Diagram** models how an entity changes state in response to events. Data itself may not be the primary focus, but it is useful when the **state of data changes over its lifecycle**.

        ```mermaid
        stateDiagram-v2
            [*] --> Created

            Created --> PendingPayment: Submit order
            PendingPayment --> Paid: Payment successful
            PendingPayment --> PaymentFailed: Payment failed

            PaymentFailed --> PendingPayment: Retry payment
            Paid --> Processing: Start fulfillment
            Processing --> Shipped: Ship order
            Shipped --> Delivered: Delivery confirmed

            Delivered --> [*]
        ```

        -   **Best for:** Understanding how an entity's data/state changes as it passes through a system.

    8. **Entity-Relationship Diagram (ERD)**: An **Entity-Relationship Diagram** focuses on the structure and relationships of data rather than the runtime movement of data.

        > It is important for understanding where data is stored and how different data entities relate.

        ```mermaid
        erDiagram
            CUSTOMER ||--o{ ORDER : places
            ORDER ||--|{ ORDER_ITEM : contains
            PRODUCT ||--o{ ORDER_ITEM : appears_in
            ORDER ||--o| PAYMENT : has

            CUSTOMER {
                int customer_id PK
                string name
                string email
            }

            ORDER {
                int order_id PK
                int customer_id FK
                date order_date
                string status
            }

            ORDER_ITEM {
                int order_item_id PK
                int order_id FK
                int product_id FK
                int quantity
            }

            PRODUCT {
                int product_id PK
                string name
                decimal price
            }

            PAYMENT {
                int payment_id PK
                int order_id FK
                decimal amount
                string status
            }
        ```

        -   **Best for:** Understanding data storage, relationships, ownership, and database structure.

    9. **System / Architecture Data-Flow Diagram**: Architecture diagrams can show how data moves between major services, applications, databases, queues, and external systems. These are particularly useful in distributed systems and microservice architectures.

        ```mermaid
        flowchart LR
            Client[Web / Mobile Client]
            Gateway[API Gateway]
            Orders[Order Service]
            Inventory[Inventory Service]
            Payment[Payment Service]
            Queue[[Message Queue]]
            DB1[(Order DB)]
            DB2[(Inventory DB)]
            DB3[(Payment DB)]

            Client -->|HTTP request| Gateway
            Gateway -->|Order request| Orders
            Orders -->|Order data| DB1
            Orders -->|Reserve inventory| Inventory
            Inventory -->|Inventory data| DB2
            Orders -->|Payment request| Payment
            Payment -->|Payment data| DB3
            Orders -->|Order-created event| Queue
            Queue -->|Event| Inventory
        ```

        -   **Best for:** Understanding data movement across services and infrastructure.

    10. **Sequence Flow for Event-Driven Systems**: For event-driven architectures, an **event-flow diagram** can show how data is published as events and consumed asynchronously by different services.

        ```mermaid
        flowchart LR
            OrderService[Order Service]
            Bus[[Event Bus]]
            Inventory[Inventory Service]
            Email[Notification Service]
            Analytics[Analytics Service]
            InventoryDB[(Inventory DB)]
            AnalyticsDB[(Analytics DB)]

            OrderService -->|OrderCreated event| Bus
            Bus -->|OrderCreated| Inventory
            Bus -->|OrderCreated| Email
            Bus -->|OrderCreated| Analytics

            Inventory -->|Update stock| InventoryDB
            Analytics -->|Store metrics| AnalyticsDB
        ```

        -   **Best for:** Understanding asynchronous data distribution through events, queues, and message brokers.

    11. **ETL / Data Pipeline Diagram**: A **data pipeline diagram** shows how data is extracted, transformed, transported, and loaded into another system. It is particularly common in data engineering, analytics, and machine-learning systems.

        ```mermaid
        flowchart LR
            Sources[(Operational Databases)]
            Files[(CSV / JSON Files)]
            API[External APIs]

            Extract[Extract]
            Transform[Transform / Clean]
            Load[Load]
            Warehouse[(Data Warehouse)]
            BI[BI / Analytics]

            Sources --> Extract
            Files --> Extract
            API --> Extract
            Extract --> Transform
            Transform --> Load
            Load --> Warehouse
            Warehouse --> BI
        ```

        -   **Best for:** Understanding movement and transformation of data through a data-processing pipeline.

    12. **C4 Container Diagram**: A **C4 Container Diagram** shows the major applications/services inside a system and how they communicate. It is not specifically a data-flow diagram, but arrows can be annotated with the data or protocols being exchanged.

        ```mermaid
        flowchart LR
            User[Customer]

            Web[Web Application]
            API[Backend API]
            DB[(Database)]
            Payment[Payment System]
            Email[Email System]

            User -->|HTTPS / user actions| Web
            Web -->|JSON / HTTPS| API
            API -->|SQL / customer & order data| DB
            API -->|Payment request| Payment
            API -->|Email message| Email
        ```

        -   **Best for:** Understanding data movement between major application components.


    -   **Which Diagram Should You Use?**:

        | Diagram                            | Main Focus                       |          Shows Data Flow? | Typical Use                    |
        | ---------------------------------- | -------------------------------- | ------------------------: | ------------------------------ |
        | **Context Diagram**                | System boundary                  |                       Yes | System scope                   |
        | **DFD**                            | Data movement                    | **Yes — primary purpose** | Requirements & system analysis |
        | **Levelled DFD**                   | Hierarchical data movement       | **Yes — primary purpose** | Decomposing complex systems    |
        | **Activity Diagram**               | Workflow/process                 |                       Yes | Business/application processes |
        | **Sequence Diagram**               | Time-ordered interactions        |                   **Yes** | API/component interactions     |
        | **Communication Diagram**          | Component relationships/messages |                   **Yes** | Object/component communication |
        | **State Machine Diagram**          | State transitions                |                Indirectly | Entity lifecycle               |
        | **ERD**                            | Data structure/relationships     |             No, primarily | Database design                |
        | **Architecture Data-Flow Diagram** | System/service communication     |                   **Yes** | Distributed systems            |
        | **Event-Flow Diagram**             | Event propagation                |                   **Yes** | Event-driven systems           |
        | **ETL/Data Pipeline**              | Data processing pipeline         | **Yes — primary purpose** | Analytics/data engineering     |
        | **C4 Container Diagram**           | Software architecture            |                       Yes | Architecture communication     |


        -   **A useful rule of thumb is**:

            ```text
            What are you trying to understand?
                        │
                ┌───────┴────────┐
                │                │
            "Where does       "How does
            data go?"         the system work?"
                │                │
                ▼                ▼
                DFD            Activity Diagram
                │
                ├── System boundary? ──► Context Diagram
                │
                ├── Need more detail? ─► Levelled DFD
                │
                ├── Between services? ─► Architecture Data Flow
                │
                ├── Via events? ───────► Event-Flow Diagram
                │
                └── Through ETL? ──────► Data Pipeline
            ```

            -   For **database structure**, use an **ERD**.
            -   For **time-ordered communication**, use a **Sequence Diagram**.
            -   For **entity lifecycle/state changes**, use a **State Machine Diagram**.
            -   For **overall software architecture**, use a **C4 diagram**.

        -   **The most important distinction**

            -   e question is specifically **"I want to understand how data flows through my software system."** then start with a **Context Diagram → DFD → Levelled DFD**.
            -    use **Sequence Diagrams** when you need to understand the runtime interaction between components, and **Architecture/Event/Data Pipeline diagrams** when the system becomes distributed or data-intensive.

            ```text
                            System understanding
                                    │
                        ┌───────────┴───────────┐
                        │                       │
                Data perspective        Behavior perspective
                        │                       │
                        ▼                       ▼
                    Context                 Activity
                        │
                        ▼
                        DFD
                        │
                ┌─────┼──────────┐
                ▼     ▼          ▼
            Levelled  Event     Pipeline
                DFD     Flow
                │
                ▼
            Architecture
            Data Flow
            ```


    </details>

---

-   <details><summary style="font-size:25px;color:Orange">Lucidchart</summary>

    -   [How to Use Lucidchart for System Design](https://www.youtube.com/watch?v=zoqUniosOLE)

    Designing a web application involves several stages—from mapping out the user journey to building wireframes and technical architecture. Lucidchart is a versatile tool for all these steps.

    1. **Planning User Journeys & Flows**: Before you design the interface, you need to understand how a user moves through the app.

        * **User Flows:** Use standard flowchart shapes to map the sequence of steps a user takes (e.g., Login → Dashboard → Settings).
        * **Logical Branching:** Use decision diamonds to show what happens if a user is logged in vs. logged out.

    2. **Creating Wireframes (UI/UX)**: Lucidchart has built-in **UI Mockup** shape libraries that allow you to create low-fidelity wireframes.

        * **Shape Libraries:** Press "M" on your keyboard and search for "UI Mockups," "iOS Mockups," or "Android Mockups."
        * **Standard Elements:** Drag and drop browser windows, search bars, buttons, and text placeholders to build your page layout.
        * **Interactivity:** Use **Hotspots** and **Layers** to make your wireframe interactive. For example, clicking a "Submit" button can trigger a layer that shows a "Success" popup.

    3. **Designing Technical Architecture**: For the developers on your team, you can design the back-end structure.

        * **ER Diagrams (ERDs):** Use the ERD shape library to design your database schema, showing tables, keys, and relationships.
        * **UML Diagrams:** Create sequence diagrams or class diagrams to show how different parts of your software communicate.
        * **Data Import:** You can even import data from your actual database to automatically generate a diagram in Lucidchart.

    4. **Collaboration & Feedback**

        * **Real-time Editing:** Multiple team members can work on the same wireframe at once.
        * **Commenting:** Use the commenting feature to tag developers or stakeholders on specific design elements to get feedback without leaving the canvas.

    </details>

---

