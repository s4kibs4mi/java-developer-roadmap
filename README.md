# Java Developer Roadmap

> 🎓 **Following this roadmap to learn Java and backend engineering?**  
> Continue with structured courses, projects, and guided learning on **[Tarkev →](https://tarkev.com/courses?lang=en&roadmap=backend-engineering&utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=backend-roadmap)**

> Roadmap to becoming a [Java](https://g.co/kgs/bzeRda) developer in 2027:

Below you can find a chart demonstrating the paths that you can take and the libraries that you would want to learn to
become a Java developer. I made this chart as a tip for everyone who asks me, "What should I learn next as a Java
developer?"

[中文版](./i18n/zh-CN/ReadMe-zh-CN.md)

## Disclaimer

> The purpose of this roadmap is to give you an idea about the landscape. The roadmap will guide you if you are
> confused about what to learn next, rather than encouraging you to pick what is hip and trendy.
>
> You should grow some understanding of why one tool would be better suited for some cases than another, and remember
> that hip and trendy does not always mean best suited for the job.

## Give a Star! :star:

If you like this project or are using it to learn, please give it a star. Thanks!

## Roadmap

🟨 Personal must know &nbsp; 🟧 Good to know &nbsp; ⬜ Possibilities

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 25, 'rankSpacing': 5, 'curve': 'basis', 'wrappingWidth': 400}}}%%
flowchart TD
    classDef must fill:#ffff66,stroke:#000000,color:#000000
    classDef good fill:#ffcc99,stroke:#000000,color:#000000
    classDef maybe fill:#cccccc,stroke:#000000,color:#000000
    classDef text fill:transparent,stroke:transparent,color:#333333
    classDef dot fill:#647687,stroke:#314354,color:#647687
    classDef title fill:transparent,stroke:transparent,color:#000000,font-size:22px
    classDef endpoint fill:#ffffcc,stroke:#000000,color:#000000,font-size:18px
    classDef list fill:transparent,stroke:transparent

    start["Java Developer in 2027"]:::title

    j1((" ")):::dot
    start --- j1
    %% 1. Learn the Prerequisites
    s1["Learn the Prerequisites"]:::must
    j1 --- s1
    s1_Java["Java"]:::must
    s1 --- s1_Java
    subgraph s1_Java_list[" "]
        direction TB
        s1_Java_JDK_25_LTS_SDKMAN["JDK 25 LTS & SDKMAN"]:::must
        s1_Java_Java_CLI_JShell["Java CLI & JShell"]:::must
        s1_Java_Variables_constants_types_br_functions_packages["Variables, constants, types,<br/>functions, packages"]:::must
        s1_Java_Arrays_collections["Arrays & collections"]:::must
        s1_Java_References_classes_methods["References, classes, methods"]:::must
        s1_Java_Interfaces["Interfaces"]:::must
        s1_Java_Records_sealed_classes_br_pattern_matching["Records, sealed classes,<br/>pattern matching"]:::must
        s1_Java_Exception_handling["Exception handling"]:::must
        s1_Java_Threads["Threads"]:::must
        s1_Java_Virtual_threads["Virtual threads"]:::must
        s1_Java_JDK_25_LTS_SDKMAN ~~~ s1_Java_Java_CLI_JShell ~~~ s1_Java_Variables_constants_types_br_functions_packages ~~~ s1_Java_Arrays_collections ~~~ s1_Java_References_classes_methods ~~~ s1_Java_Interfaces ~~~ s1_Java_Records_sealed_classes_br_pattern_matching ~~~ s1_Java_Exception_handling ~~~ s1_Java_Threads ~~~ s1_Java_Virtual_threads
    end
    s1_Java -.- s1_Java_JDK_25_LTS_SDKMAN
    s1_Gradle_Maven["Gradle / Maven"]:::must
    s1 --- s1_Gradle_Maven
    subgraph s1_Gradle_Maven_list[" "]
        direction TB
        s1_Gradle_Maven_Dependency_management["Dependency management"]:::must
        s1_Gradle_Maven_Semantic_versioning["Semantic versioning"]:::must
        s1_Gradle_Maven_Versions_scripts_repositories["Versions, scripts, repositories"]:::must
        s1_Gradle_Maven_Dependency_management ~~~ s1_Gradle_Maven_Semantic_versioning ~~~ s1_Gradle_Maven_Versions_scripts_repositories
    end
    s1_Gradle_Maven -.- s1_Gradle_Maven_Dependency_management
    s1_SQL_fundamentals["SQL fundamentals"]:::must
    s1 --- s1_SQL_fundamentals
    subgraph s1_SQL_fundamentals_list[" "]
        direction TB
        s1_SQL_fundamentals_Basic_SQL_syntax["Basic SQL syntax"]:::must
    end
    s1_SQL_fundamentals -.- s1_SQL_fundamentals_Basic_SQL_syntax
    %% 2. General Development Skills
    s2["General Development Skills"]:::must
    j1 --- s2
    subgraph s2_list[" "]
        direction TB
        s2_Git["Git"]:::must
        s2_HTTP_HTTPS["HTTP / HTTPS"]:::must
        s2_Data_structures_algorithms["Data structures & algorithms"]:::must
        s2_Scrum_Kanban_etc["Scrum, Kanban, etc."]:::must
        s2_Basic_auth_OAuth_JWT["Basic auth, OAuth, JWT"]:::must
        s2_SOLID_YAGNI_KISS_DRY["SOLID, YAGNI, KISS, DRY"]:::must
        s2_Git ~~~ s2_HTTP_HTTPS ~~~ s2_Data_structures_algorithms ~~~ s2_Scrum_Kanban_etc ~~~ s2_Basic_auth_OAuth_JWT ~~~ s2_SOLID_YAGNI_KISS_DRY
    end
    s2 -.- s2_Git

    j2((" ")):::dot
    j1 --- j2
    s1_Java_Virtual_threads ~~~ j2
    s1_Gradle_Maven_Versions_scripts_repositories ~~~ j2
    s1_SQL_fundamentals_Basic_SQL_syntax ~~~ j2
    s2_SOLID_YAGNI_KISS_DRY ~~~ j2
    %% 3. CLI
    s3["CLI"]:::must
    j2 --- s3
    subgraph s3_list[" "]
        direction TB
        s3_picocli["picocli"]:::must
        s3_JCommander["JCommander"]:::good
        s3_picocli ~~~ s3_JCommander
    end
    s3 -.- s3_picocli
    %% 4. Web Frameworks + Routers
    s4["Web Frameworks + Routers"]:::must
    j2 --- s4
    subgraph s4_list[" "]
        direction TB
        s4_Spring_Boot["Spring Boot"]:::must
        s4_Quarkus["Quarkus"]:::must
        s4_Micronaut["Micronaut"]:::good
        s4_Helidon["Helidon"]:::good
        s4_Javalin["Javalin"]:::good
        s4_Vert_x["Vert.x"]:::good
        s4_Dropwizard["Dropwizard"]:::maybe
        s4_Spring_Boot ~~~ s4_Quarkus ~~~ s4_Micronaut ~~~ s4_Helidon ~~~ s4_Javalin ~~~ s4_Vert_x ~~~ s4_Dropwizard
    end
    s4 -.- s4_Spring_Boot

    j3((" ")):::dot
    j2 --- j3
    s3_JCommander ~~~ j3
    s4_Dropwizard ~~~ j3
    %% 5. Databases
    s5["Databases"]:::must
    j3 --- s5
    s5_Relational["Relational"]:::must
    s5 --- s5_Relational
    subgraph s5_Relational_list[" "]
        direction TB
        s5_Relational_PostgreSQL["PostgreSQL"]:::must
        s5_Relational_MySQL["MySQL"]:::good
        s5_Relational_SQL_Server["SQL Server"]:::good
        s5_Relational_MariaDB["MariaDB"]:::maybe
        s5_Relational_Oracle["Oracle"]:::maybe
        s5_Relational_PostgreSQL ~~~ s5_Relational_MySQL ~~~ s5_Relational_SQL_Server ~~~ s5_Relational_MariaDB ~~~ s5_Relational_Oracle
    end
    s5_Relational -.- s5_Relational_PostgreSQL
    s5_Migrations["Migrations"]:::must
    s5 --- s5_Migrations
    subgraph s5_Migrations_list[" "]
        direction TB
        s5_Migrations_Flyway["Flyway"]:::must
        s5_Migrations_Liquibase["Liquibase"]:::good
        s5_Migrations_Flyway ~~~ s5_Migrations_Liquibase
    end
    s5_Migrations -.- s5_Migrations_Flyway
    s5_Cloud_Databases["Cloud Databases"]:::good
    s5 --- s5_Cloud_Databases
    subgraph s5_Cloud_Databases_list[" "]
        direction TB
        s5_Cloud_Databases_Azure_CosmosDB["Azure CosmosDB"]:::must
        s5_Cloud_Databases_Amazon_DynamoDB["Amazon DynamoDB"]:::good
        s5_Cloud_Databases_Azure_CosmosDB ~~~ s5_Cloud_Databases_Amazon_DynamoDB
    end
    s5_Cloud_Databases -.- s5_Cloud_Databases_Azure_CosmosDB
    s5_Search_Engines["Search Engines"]:::good
    s5 --- s5_Search_Engines
    subgraph s5_Search_Engines_list[" "]
        direction TB
        s5_Search_Engines_Elasticsearch["Elasticsearch"]:::must
        s5_Search_Engines_OpenSearch["OpenSearch"]:::good
        s5_Search_Engines_Algolia["Algolia"]:::maybe
        s5_Search_Engines_Elasticsearch ~~~ s5_Search_Engines_OpenSearch ~~~ s5_Search_Engines_Algolia
    end
    s5_Search_Engines -.- s5_Search_Engines_Elasticsearch
    s5_NoSQL["NoSQL"]:::good
    s5 --- s5_NoSQL
    subgraph s5_NoSQL_list[" "]
        direction TB
        s5_NoSQL_MongoDB["MongoDB"]:::must
        s5_NoSQL_Redis["Redis"]:::must
        s5_NoSQL_Apache_Cassandra["Apache Cassandra"]:::must
        s5_NoSQL_Valkey["Valkey"]:::good
        s5_NoSQL_ClickHouse["ClickHouse"]:::good
        s5_NoSQL_InfluxDB["InfluxDB"]:::good
        s5_NoSQL_CouchDB["CouchDB"]:::maybe
        s5_NoSQL_MongoDB ~~~ s5_NoSQL_Redis ~~~ s5_NoSQL_Apache_Cassandra ~~~ s5_NoSQL_Valkey ~~~ s5_NoSQL_ClickHouse ~~~ s5_NoSQL_InfluxDB ~~~ s5_NoSQL_CouchDB
    end
    s5_NoSQL -.- s5_NoSQL_MongoDB
    s5_Vector_Search["Vector Search"]:::good
    s5 --- s5_Vector_Search
    subgraph s5_Vector_Search_list[" "]
        direction TB
        s5_Vector_Search_pgvector["pgvector"]:::must
        s5_Vector_Search_Weaviate["Weaviate"]:::good
        s5_Vector_Search_pgvector ~~~ s5_Vector_Search_Weaviate
    end
    s5_Vector_Search -.- s5_Vector_Search_pgvector
    s5_Database_Clients["Database Clients"]:::good
    s5 --- s5_Database_Clients
    subgraph s5_Database_Clients_list[" "]
        direction TB
        s5_Database_Clients_Rida["Rida"]:::good
    end
    s5_Database_Clients -.- s5_Database_Clients_Rida
    %% 6. ORMs / Data Access
    s6["ORMs / Data Access"]:::must
    j3 --- s6
    subgraph s6_list[" "]
        direction TB
        s6_Hibernate["Hibernate"]:::must
        s6_Spring_Data_JPA["Spring Data JPA"]:::must
        s6_jOOQ["jOOQ"]:::good
        s6_MyBatis["MyBatis"]:::good
        s6_Ebean["Ebean"]:::maybe
        s6_Hibernate ~~~ s6_Spring_Data_JPA ~~~ s6_jOOQ ~~~ s6_MyBatis ~~~ s6_Ebean
    end
    s6 -.- s6_Hibernate

    j4((" ")):::dot
    j3 --- j4
    s5_Relational_Oracle ~~~ j4
    s5_Migrations_Liquibase ~~~ j4
    s5_Cloud_Databases_Amazon_DynamoDB ~~~ j4
    s5_Search_Engines_Algolia ~~~ j4
    s5_NoSQL_CouchDB ~~~ j4
    s5_Vector_Search_Weaviate ~~~ j4
    s5_Database_Clients_Rida ~~~ j4
    s6_Ebean ~~~ j4
    %% 7. Caching
    s7["Caching"]:::must
    j4 --- s7
    subgraph s7_list[" "]
        direction TB
        s7_Caffeine["Caffeine"]:::must
    end
    s7 -.- s7_Caffeine
    s7_Distributed_Cache["Distributed Cache"]:::must
    s7 --- s7_Distributed_Cache
    subgraph s7_Distributed_Cache_list[" "]
        direction TB
        s7_Distributed_Cache_Lettuce["Lettuce"]:::must
        s7_Distributed_Cache_Jedis["Jedis"]:::good
        s7_Distributed_Cache_Redisson["Redisson"]:::good
        s7_Distributed_Cache_Java_Memcached["Java-Memcached"]:::good
        s7_Distributed_Cache_Lettuce ~~~ s7_Distributed_Cache_Jedis ~~~ s7_Distributed_Cache_Redisson ~~~ s7_Distributed_Cache_Java_Memcached
    end
    s7_Distributed_Cache -.- s7_Distributed_Cache_Lettuce
    %% 8. Logging
    s8["Logging"]:::must
    j4 --- s8
    s8_Log_Frameworks["Log Frameworks"]:::must
    s8 --- s8_Log_Frameworks
    subgraph s8_Log_Frameworks_list[" "]
        direction TB
        s8_Log_Frameworks_SLF4J["SLF4J"]:::must
        s8_Log_Frameworks_Logback["Logback"]:::must
        s8_Log_Frameworks_Log4j_2["Log4j 2"]:::must
        s8_Log_Frameworks_TinyLog["TinyLog"]:::good
        s8_Log_Frameworks_SLF4J ~~~ s8_Log_Frameworks_Logback ~~~ s8_Log_Frameworks_Log4j_2 ~~~ s8_Log_Frameworks_TinyLog
    end
    s8_Log_Frameworks -.- s8_Log_Frameworks_SLF4J
    s8_Log_Management_System["Log Management System"]:::good
    s8 --- s8_Log_Management_System
    subgraph s8_Log_Management_System_list[" "]
        direction TB
        s8_Log_Management_System_ELK_Stack["ELK Stack"]:::must
        s8_Log_Management_System_Sentry_io["Sentry.io"]:::good
        s8_Log_Management_System_Loggly["Loggly"]:::maybe
        s8_Log_Management_System_ELK_Stack ~~~ s8_Log_Management_System_Sentry_io ~~~ s8_Log_Management_System_Loggly
    end
    s8_Log_Management_System -.- s8_Log_Management_System_ELK_Stack

    j5((" ")):::dot
    j4 --- j5
    s7_Caffeine ~~~ j5
    s7_Distributed_Cache_Java_Memcached ~~~ j5
    s8_Log_Frameworks_TinyLog ~~~ j5
    s8_Log_Management_System_Loggly ~~~ j5
    %% 9. Observability
    s9["Observability"]:::must
    j5 --- s9
    subgraph s9_list[" "]
        direction TB
        s9_OpenTelemetry["OpenTelemetry"]:::must
        s9_Micrometer["Micrometer"]:::must
        s9_Prometheus["Prometheus"]:::good
        s9_Grafana["Grafana"]:::good
        s9_OpenTelemetry ~~~ s9_Micrometer ~~~ s9_Prometheus ~~~ s9_Grafana
    end
    s9 -.- s9_OpenTelemetry
    %% 10. Real-Time Communication
    s10["Real-Time Communication"]:::must
    j5 --- s10
    subgraph s10_list[" "]
        direction TB
        s10_Spring_WebSocket["Spring WebSocket"]:::must
        s10_Server_Sent_Events["Server-Sent Events"]:::good
        s10_Netty["Netty"]:::good
        s10_netty_socketio["netty-socketio"]:::maybe
        s10_Spring_WebSocket ~~~ s10_Server_Sent_Events ~~~ s10_Netty ~~~ s10_netty_socketio
    end
    s10 -.- s10_Spring_WebSocket

    j6((" ")):::dot
    j5 --- j6
    s9_Grafana ~~~ j6
    s10_netty_socketio ~~~ j6
    %% 11. API Clients
    s11["API Clients"]:::must
    j6 --- s11
    subgraph s11_list[" "]
        direction TB
        s11_GraphQL["GraphQL"]:::good
    end
    s11 -.- s11_GraphQL
    s11_REST["REST"]:::must
    s11 --- s11_REST
    subgraph s11_REST_list[" "]
        direction TB
        s11_REST_JDK_HttpClient["JDK HttpClient"]:::must
        s11_REST_Spring_RestClient["Spring RestClient"]:::must
        s11_REST_OkHttp["OkHttp"]:::good
        s11_REST_OpenFeign["OpenFeign"]:::good
        s11_REST_Retrofit["Retrofit"]:::good
        s11_REST_JDK_HttpClient ~~~ s11_REST_Spring_RestClient ~~~ s11_REST_OkHttp ~~~ s11_REST_OpenFeign ~~~ s11_REST_Retrofit
    end
    s11_REST -.- s11_REST_JDK_HttpClient
    %% 12. Good to Know Libraries
    s12["Good to Know Libraries"]:::must
    j6 --- s12
    subgraph s12_list[" "]
        direction TB
        s12_Jackson["Jackson"]:::must
        s12_Spring_Security["Spring Security"]:::must
        s12_Bean_Validation["Bean Validation"]:::good
        s12_Keycloak["Keycloak"]:::good
        s12_JJWT["JJWT"]:::good
        s12_Bouncy_Castle["Bouncy Castle"]:::good
        s12_Project_Reactor["Project Reactor"]:::good
        s12_Jackson ~~~ s12_Spring_Security ~~~ s12_Bean_Validation ~~~ s12_Keycloak ~~~ s12_JJWT ~~~ s12_Bouncy_Castle ~~~ s12_Project_Reactor
    end
    s12 -.- s12_Jackson

    j7((" ")):::dot
    j6 --- j7
    s11_GraphQL ~~~ j7
    s11_REST_Retrofit ~~~ j7
    s12_Project_Reactor ~~~ j7
    %% 13. Testing
    s13["Testing"]:::must
    j7 --- s13
    s13_Unit_Testing["Unit Testing"]:::must
    s13 --- s13_Unit_Testing
    s13_Unit_Testing_Frameworks["Frameworks"]:::must
    s13_Unit_Testing --- s13_Unit_Testing_Frameworks
    subgraph s13_Unit_Testing_Frameworks_list[" "]
        direction TB
        s13_Unit_Testing_Frameworks_JUnit_6["JUnit 6"]:::must
        s13_Unit_Testing_Frameworks_Citrus_Framework["Citrus Framework"]:::good
        s13_Unit_Testing_Frameworks_JUnit_6 ~~~ s13_Unit_Testing_Frameworks_Citrus_Framework
    end
    s13_Unit_Testing_Frameworks -.- s13_Unit_Testing_Frameworks_JUnit_6
    s13_Unit_Testing_Mocking["Mocking"]:::must
    s13_Unit_Testing --- s13_Unit_Testing_Mocking
    subgraph s13_Unit_Testing_Mocking_list[" "]
        direction TB
        s13_Unit_Testing_Mocking_Mockito["Mockito"]:::good
    end
    s13_Unit_Testing_Mocking -.- s13_Unit_Testing_Mocking_Mockito
    s13_Unit_Testing_Assertion["Assertion"]:::must
    s13_Unit_Testing --- s13_Unit_Testing_Assertion
    subgraph s13_Unit_Testing_Assertion_list[" "]
        direction TB
        s13_Unit_Testing_Assertion_AssertJ["AssertJ"]:::good
    end
    s13_Unit_Testing_Assertion -.- s13_Unit_Testing_Assertion_AssertJ
    s13_Integration_Testing["Integration Testing"]:::good
    s13 --- s13_Integration_Testing
    subgraph s13_Integration_Testing_list[" "]
        direction TB
        s13_Integration_Testing_Testcontainers["Testcontainers"]:::must
        s13_Integration_Testing_WireMock["WireMock"]:::must
        s13_Integration_Testing_Awaitility["Awaitility"]:::good
        s13_Integration_Testing_Testcontainers ~~~ s13_Integration_Testing_WireMock ~~~ s13_Integration_Testing_Awaitility
    end
    s13_Integration_Testing -.- s13_Integration_Testing_Testcontainers
    s13_E2E_Testing["E2E Testing"]:::good
    s13 --- s13_E2E_Testing
    subgraph s13_E2E_Testing_list[" "]
        direction TB
        s13_E2E_Testing_Playwright_for_Java["Playwright for Java"]:::good
        s13_E2E_Testing_Selenium["Selenium"]:::good
        s13_E2E_Testing_Playwright_for_Java ~~~ s13_E2E_Testing_Selenium
    end
    s13_E2E_Testing -.- s13_E2E_Testing_Playwright_for_Java
    s13_Load_Performance["Load & Performance"]:::good
    s13 --- s13_Load_Performance
    subgraph s13_Load_Performance_list[" "]
        direction TB
        s13_Load_Performance_Gatling["Gatling"]:::good
        s13_Load_Performance_JMeter["JMeter"]:::good
        s13_Load_Performance_JMH["JMH"]:::good
        s13_Load_Performance_Gatling ~~~ s13_Load_Performance_JMeter ~~~ s13_Load_Performance_JMH
    end
    s13_Load_Performance -.- s13_Load_Performance_Gatling
    s13_Architecture_Tests["Architecture Tests"]:::good
    s13 --- s13_Architecture_Tests
    subgraph s13_Architecture_Tests_list[" "]
        direction TB
        s13_Architecture_Tests_ArchUnit["ArchUnit"]:::good
    end
    s13_Architecture_Tests -.- s13_Architecture_Tests_ArchUnit
    %% 14. Task Scheduling
    s14["Task Scheduling"]:::good
    j7 --- s14
    subgraph s14_list[" "]
        direction TB
        s14_Quartz["Quartz"]:::must
        s14_JobRunr["JobRunr"]:::good
        s14_ShedLock["ShedLock"]:::good
        s14_cron_utils["cron-utils"]:::good
        s14_Quartz ~~~ s14_JobRunr ~~~ s14_ShedLock ~~~ s14_cron_utils
    end
    s14 -.- s14_Quartz

    j8((" ")):::dot
    j7 --- j8
    s13_Unit_Testing_Frameworks_Citrus_Framework ~~~ j8
    s13_Unit_Testing_Mocking_Mockito ~~~ j8
    s13_Unit_Testing_Assertion_AssertJ ~~~ j8
    s13_Integration_Testing_Awaitility ~~~ j8
    s13_E2E_Testing_Selenium ~~~ j8
    s13_Load_Performance_JMH ~~~ j8
    s13_Architecture_Tests_ArchUnit ~~~ j8
    s14_cron_utils ~~~ j8
    %% 15. AI / LLM
    s15["AI / LLM"]:::must
    j8 --- s15
    subgraph s15_list[" "]
        direction TB
        s15_Spring_AI["Spring AI"]:::must
        s15_LangChain4j["LangChain4j"]:::must
        s15_LangGraph4j["LangGraph4j"]:::good
        s15_MCP_Java_SDK["MCP Java SDK"]:::good
        s15_Spring_AI ~~~ s15_LangChain4j ~~~ s15_LangGraph4j ~~~ s15_MCP_Java_SDK
    end
    s15 -.- s15_Spring_AI
    %% 16. Microservices
    s16["Microservices"]:::good
    j8 --- s16
    s16_Message_Broker["Message Broker"]:::must
    s16 --- s16_Message_Broker
    subgraph s16_Message_Broker_list[" "]
        direction TB
        s16_Message_Broker_Apache_Kafka["Apache Kafka"]:::must
        s16_Message_Broker_RabbitMQ["RabbitMQ"]:::must
        s16_Message_Broker_Apache_Pulsar["Apache Pulsar"]:::maybe
        s16_Message_Broker_ActiveMQ["ActiveMQ"]:::maybe
        s16_Message_Broker_Apache_Kafka ~~~ s16_Message_Broker_RabbitMQ ~~~ s16_Message_Broker_Apache_Pulsar ~~~ s16_Message_Broker_ActiveMQ
    end
    s16_Message_Broker -.- s16_Message_Broker_Apache_Kafka
    s16_Stream_Processing["Stream Processing"]:::good
    s16 --- s16_Stream_Processing
    subgraph s16_Stream_Processing_list[" "]
        direction TB
        s16_Stream_Processing_Kafka_Streams["Kafka Streams"]:::good
    end
    s16_Stream_Processing -.- s16_Stream_Processing_Kafka_Streams
    s16_Frameworks_Resilience["Frameworks & Resilience"]:::must
    s16 --- s16_Frameworks_Resilience
    subgraph s16_Frameworks_Resilience_list[" "]
        direction TB
        s16_Frameworks_Resilience_Spring_Cloud["Spring Cloud"]:::must
        s16_Frameworks_Resilience_Resilience4j["Resilience4j"]:::must
        s16_Frameworks_Resilience_Eureka["Eureka"]:::maybe
        s16_Frameworks_Resilience_Armeria["Armeria"]:::maybe
        s16_Frameworks_Resilience_Spring_Cloud ~~~ s16_Frameworks_Resilience_Resilience4j ~~~ s16_Frameworks_Resilience_Eureka ~~~ s16_Frameworks_Resilience_Armeria
    end
    s16_Frameworks_Resilience -.- s16_Frameworks_Resilience_Spring_Cloud
    s16_RPC["RPC"]:::must
    s16 --- s16_RPC
    subgraph s16_RPC_list[" "]
        direction TB
        s16_RPC_gRPC_Java["gRPC-Java"]:::must
        s16_RPC_Protocol_Buffers["Protocol Buffers"]:::must
        s16_RPC_Thrift["Thrift"]:::maybe
        s16_RPC_gRPC_Java ~~~ s16_RPC_Protocol_Buffers ~~~ s16_RPC_Thrift
    end
    s16_RPC -.- s16_RPC_gRPC_Java
    s16_Workflow_Engine["Workflow Engine"]:::must
    s16 --- s16_Workflow_Engine
    subgraph s16_Workflow_Engine_list[" "]
        direction TB
        s16_Workflow_Engine_Temporal["Temporal"]:::must
    end
    s16_Workflow_Engine -.- s16_Workflow_Engine_Temporal

    j9((" ")):::dot
    j8 --- j9
    s15_MCP_Java_SDK ~~~ j9
    s16_Message_Broker_ActiveMQ ~~~ j9
    s16_Stream_Processing_Kafka_Streams ~~~ j9
    s16_Frameworks_Resilience_Armeria ~~~ j9
    s16_RPC_Thrift ~~~ j9
    s16_Workflow_Engine_Temporal ~~~ j9
    %% 17. Deployment / Cloud Native
    s17["Deployment / Cloud Native"]:::must
    j9 --- s17
    subgraph s17_list[" "]
        direction TB
        s17_Kubernetes["Kubernetes"]:::must
    end
    s17 -.- s17_Kubernetes
    s17_Containers["Containers"]:::must
    s17 --- s17_Containers
    subgraph s17_Containers_list[" "]
        direction TB
        s17_Containers_Docker["Docker"]:::must
        s17_Containers_Jib["Jib"]:::good
        s17_Containers_Buildpacks["Buildpacks"]:::good
        s17_Containers_Docker ~~~ s17_Containers_Jib ~~~ s17_Containers_Buildpacks
    end
    s17_Containers -.- s17_Containers_Docker
    s17_Fast_Startup["Fast Startup"]:::good
    s17 --- s17_Fast_Startup
    subgraph s17_Fast_Startup_list[" "]
        direction TB
        s17_Fast_Startup_GraalVM_Native_Image["GraalVM Native Image"]:::good
        s17_Fast_Startup_Project_Leyden["Project Leyden"]:::good
        s17_Fast_Startup_CRaC["CRaC"]:::maybe
        s17_Fast_Startup_GraalVM_Native_Image ~~~ s17_Fast_Startup_Project_Leyden ~~~ s17_Fast_Startup_CRaC
    end
    s17_Fast_Startup -.- s17_Fast_Startup_GraalVM_Native_Image
    %% 18. Java Patterns
    s18["Java Patterns"]:::must
    j9 --- s18
    subgraph s18_list[" "]
        direction TB
        s18_Creational["Creational"]:::good
        s18_Structural["Structural"]:::good
        s18_Behavioral["Behavioral"]:::good
        s18_Synchronization["Synchronization"]:::good
        s18_Concurrency["Concurrency"]:::good
        s18_Messaging["Messaging"]:::good
        s18_Stability["Stability"]:::good
        s18_Lock["Lock"]:::good
        s18_Creational ~~~ s18_Structural ~~~ s18_Behavioral ~~~ s18_Synchronization ~~~ s18_Concurrency ~~~ s18_Messaging ~~~ s18_Stability ~~~ s18_Lock
    end
    s18 -.- s18_Creational

    finish(["Keep Learning :)"]):::endpoint
    j9 --- finish
    s17_Kubernetes ~~~ finish
    s17_Containers_Buildpacks ~~~ finish
    s17_Fast_Startup_CRaC ~~~ finish
    s18_Lock ~~~ finish
    class s1_Java_list,s1_Gradle_Maven_list,s1_SQL_fundamentals_list,s2_list,s3_list,s4_list,s5_Relational_list,s5_Migrations_list,s5_Cloud_Databases_list,s5_Search_Engines_list,s5_NoSQL_list,s5_Vector_Search_list,s5_Database_Clients_list,s6_list,s7_list,s7_Distributed_Cache_list,s8_Log_Frameworks_list,s8_Log_Management_System_list,s9_list,s10_list,s11_list,s11_REST_list,s12_list,s13_Unit_Testing_Frameworks_list,s13_Unit_Testing_Mocking_list,s13_Unit_Testing_Assertion_list,s13_Integration_Testing_list,s13_E2E_Testing_list,s13_Load_Performance_list,s13_Architecture_Tests_list,s14_list,s15_list,s16_Message_Broker_list,s16_Stream_Processing_list,s16_Frameworks_Resilience_list,s16_RPC_list,s16_Workflow_Engine_list,s17_list,s17_Containers_list,s17_Fast_Startup_list,s18_list list
```

## 🎓 Learn the Roadmap with Tarkev

A roadmap helps you understand **what to learn**.

The harder part is turning that roadmap into an actual learning journey: knowing where to start, understanding concepts deeply, building real projects, and gradually moving from Java fundamentals into backend and distributed systems engineering.

That is what I am building with **[Tarkev](https://tarkev.com/courses?lang=en&roadmap=backend-engineering&utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=backend-roadmap)**.

### Start with Java

If you're new to Java or want to strengthen your fundamentals, start with:

### ☕ Java & Object-Oriented Programming Foundation

A structured Java course designed around software-engineering fundamentals rather than only language syntax.

You will learn:

- Java fundamentals
- Object-oriented programming
- Classes, interfaces, inheritance, and composition
- Collections and generics
- Error handling
- File I/O
- Modern Java features
- Concurrency fundamentals
- Testing and software design
- Practical exercises and projects

👉 **[Start Java & OOP Foundation →](https://tarkev.com/o/tarkev/courses/java-and-object-oriented-programming-foundation?lang=en&utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=java-foundation)**

### Continue into Backend Engineering

Once you are comfortable with Java, continue through the **Tarkev Backend Engineering Roadmap**.

The goal is not simply to learn frameworks.

It is to understand **how production backend systems are designed, built, operated, and evolved**.

👉 **[Explore the Backend Engineering Roadmap →](https://tarkev.com/courses?lang=en&roadmap=backend-engineering&utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=backend-roadmap)**

### Practice on Real Databases

The Tarkev courses have you build backends against real databases. While you work through them, use **[Rida](https://rida.suberahq.com?utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=edition-2027)** to browse your tables, write and save queries, and check what your code actually wrote. It is open source (Apache-2.0).

> **The GitHub roadmap shows you what to learn. Tarkev helps you learn it step by step.**

## Resources

1. Prerequisites

   - [Java](https://www.java.com/en/download/), starting with [JDK 25 LTS](https://openjdk.org/projects/jdk/25/) (the next LTS, Java 29, is due in September 2027)
   - Modern Java: records, sealed classes, pattern matching and virtual threads
   - [SDKMAN](https://sdkman.io/) to install and switch JDKs, and [JShell](https://openjdk.org/jeps/222) to experiment
   - [Gradle](https://gradle.org/)
     or [Maven](https://maven.apache.org/)
   - [SQL](https://www.w3schools.com/sql/default.asp)

2. General Development Skills

   - Learn GIT, create a few repositories on GitHub, share your code with other people
   - Know HTTP(S) protocol, request methods (GET, POST, PUT, PATCH, DELETE, OPTIONS)
   - Don't be afraid of using Google, [Power Searching with Google](http://www.powersearchingwithGoogle.com/)
   - Read a few books about algorithms and data structures
   - Learn about implementation of a basic Authentication
   - Solid principles, etc

3. CLI Tools

   1. [picocli](https://picocli.info/)
   2. [JCommander](http://jcommander.org/)

4. Web Frameworks + Routers

   1. [Spring Boot](https://spring.io/projects/spring-boot)
   2. [Quarkus](https://quarkus.io/)
   3. [Micronaut](https://micronaut.io/)
   4. [Helidon](https://helidon.io)
   5. [Javalin](https://javalin.io/)
   6. [Vert.x](https://vertx.io/)
   7. [Dropwizard](https://www.dropwizard.io/en/stable/)

5. Databases

   1. Relational
      1. [PostgreSQL](https://www.postgresql.org/)
      2. [MySQL](https://www.mysql.com/)
      3. [SQL Server](https://www.microsoft.com/en-us/sql-server)
      4. [MariaDB](https://mariadb.org/)
      5. [Oracle](https://www.oracle.com/database/)

   2. Migrations
      - [Flyway](https://github.com/flyway/flyway)
      - [Liquibase](https://www.liquibase.com/)

   3. Cloud Databases
      - [CosmosDB](https://docs.microsoft.com/en-us/azure/cosmos-db)
      - [DynamoDB](https://aws.amazon.com/dynamodb/)

   4. Search Engines
      - [Elasticsearch](https://www.elastic.co/)
      - [OpenSearch](https://opensearch.org/)
      - [Algolia](https://www.algolia.com/)

   5. NoSQL
      - [MongoDB](https://www.mongodb.com/)
      - [Redis](https://redis.io/)
      - [Valkey](https://valkey.io/)
      - [Apache Cassandra](http://cassandra.apache.org/)
      - [ClickHouse](https://clickhouse.com/)
      - [InfluxDB](https://www.influxdata.com/)
      - [CouchDB](http://couchdb.apache.org/)

   6. Vector Search
      - [pgvector](https://github.com/pgvector/pgvector)
      - [Weaviate](https://weaviate.io)

   7. Database Clients
      - [Rida](https://rida.suberahq.com?utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=edition-2027) - AI-native, keyboard-first desktop client for PostgreSQL, MySQL, MariaDB, SQL Server, ClickHouse, MongoDB, Redis, Weaviate and SQLite

6. ORMs / Data Access

   1. [Hibernate](https://hibernate.org/)
   2. [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
   3. [jOOQ](https://www.jooq.org/)
   4. [MyBatis](https://mybatis.org/mybatis-3/)
   5. [Ebean](https://ebean.io/)

7. Caching

   1. [Caffeine](https://github.com/ben-manes/caffeine)
   2. [EHCache](http://www.ehcache.org/)
   3. [Cache2k](https://cache2k.org/)
   4. Distributed Cache
      1. [Lettuce](https://github.com/redis/lettuce)
      2. [Jedis](https://github.com/redis/jedis)
      3. [Redisson](https://github.com/redisson/redisson)
      4. [Java-Memcached](https://redislabs.com/lp/memcached-java/)
      5. [Infinispan](http://infinispan.org/)

8. Logging

   1. Log Frameworks
      - [SLF4J](https://www.slf4j.org/)
      - [Logback](https://logback.qos.ch/)
      - [Log4j 2](https://logging.apache.org/log4j/2.x/)
      - [TinyLog](http://www.tinylog.org/)

   2. Log Management System
      - [ELK Stack](https://www.elastic.co/what-is/elk-stack)
      - [Sentry.io](http://sentry.io)
      - [Loggly.com](https://loggly.com)

9. Observability

   - [OpenTelemetry](https://opentelemetry.io/docs/languages/java/)
   - [Micrometer](https://micrometer.io/)
   - [Prometheus](https://prometheus.io/)
   - [Grafana](https://grafana.com/)

10. Real-Time Communication

   1. [Spring WebSocket](https://docs.spring.io/spring-framework/reference/web/websocket.html)
   2. [Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
   3. [Netty](https://netty.io/)
   4. [netty-socketio](https://github.com/mrniko/netty-socketio)

11. API Clients

   1. REST
      - [JDK HttpClient](https://openjdk.org/groups/net/httpclient/intro.html)
      - [Spring RestClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
      - [OkHttp](https://square.github.io/okhttp/)
      - [OpenFeign](https://github.com/OpenFeign/feign)
      - [Retrofit](https://square.github.io/retrofit/)

   2. [GraphQL](https://graphql.org/)

12. Good to Know

   - [Jackson](https://github.com/FasterXML/jackson)
   - [Spring Security](https://spring.io/projects/spring-security)
   - [Bean Validation](https://beanvalidation.org/)
   - [Keycloak](https://www.keycloak.org/)
   - [JJWT](https://github.com/jwtk/jjwt)
   - [Bouncy Castle](https://www.bouncycastle.org/java.html)
   - [Project Reactor](https://projectreactor.io/)

13. Testing

   1. Unit Testing
      - [JUnit 6](https://junit.org/)
      - [Mockito](https://site.mockito.org/)
      - [AssertJ](https://assertj.github.io/doc/)
      - [CitrusFramework](https://citrusframework.org/)

   2. Integration Testing
      - [Testcontainers](https://testcontainers.com/)
      - [WireMock](https://wiremock.org/)
      - [Awaitility](https://github.com/awaitility/awaitility)

   3. E2E Testing
      - [Playwright for Java](https://playwright.dev/java/)
      - [Selenium](https://www.selenium.dev/)

   4. Load and Performance Testing
      - [Gatling](https://gatling.io/)
      - [JMeter](https://jmeter.apache.org/)
      - [JMH](https://github.com/openjdk/jmh)

   5. Architecture Testing
      - [ArchUnit](https://www.archunit.org/)

14. Task Scheduling

   - [Quartz](https://www.quartz-scheduler.org/)
   - [JobRunr](https://www.jobrunr.io/)
   - [ShedLock](https://github.com/lukas-krecan/ShedLock)
   - [cron-utils](https://github.com/jmrozanec/cron-utils)
   - [ElasticJob](https://shardingsphere.apache.org/elasticjob/)

15. AI/ML/LLM

   - [Spring AI](https://spring.io/projects/spring-ai)
   - [langchain4j](https://github.com/langchain4j/langchain4j)
   - [langgraph4j](https://github.com/langgraph4j/langgraph4j)
   - [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk)

16. MicroServices

   1. Message-Broker
      - [Apache Kafka](https://kafka.apache.org/)
      - [RabbitMQ](https://www.rabbitmq.com/)
      - [Apache Pulsar](https://pulsar.apache.org/)
      - [ActiveMQ](https://github.com/apache/activemq)

   2. Stream Processing
      - [Kafka Streams](https://kafka.apache.org/documentation/streams/)

   3. Frameworks and Resilience
      - [Spring Cloud](https://spring.io/projects/spring-cloud)
      - [Resilience4j](https://resilience4j.readme.io/)
      - [eureka](https://github.com/Netflix/eureka)
      - [armeria](https://github.com/line/armeria)

   4. RPC
      - [gRPC-Java](https://github.com/grpc/grpc-java)
      - [Protocol Buffers](https://github.com/protocolbuffers/protobuf)
      - [thrift](https://thrift.apache.org/)

   5. Workflow Engine
      - [Temporal](https://temporal.io)

17. Deployment / Cloud Native

   1. Containers
      - [Docker](https://www.docker.com/)
      - [Jib](https://github.com/GoogleContainerTools/jib)
      - [Buildpacks](https://buildpacks.io/)

   2. [Kubernetes](https://kubernetes.io/)

   3. Fast Startup
      - [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/)
      - [Project Leyden](https://openjdk.org/projects/leyden/)
      - [CRaC](https://openjdk.org/projects/crac/)

18. [Java-Patterns](https://github.com/iluwatar/java-design-patterns)

## Wrap Up

If you think the roadmap can be improved, please open a PR with any updates or submit an issue.

I will continue improving this roadmap, so you might want to star the repository and revisit it as the Java ecosystem evolves.

Idea from: [Golang Developer Roadmap](https://github.com/Alikhll/golang-developer-roadmap)

## Contribution

The roadmap is a [Mermaid](https://mermaid.js.org/) flowchart written directly in this README, and GitHub renders it for you.

To modify it:

- Edit the `mermaid` code block in the [Roadmap](#roadmap) section
- Add a library inside its topic's `subgraph` box, below the item it should follow (`~~~` keeps the box stacked top to bottom)
- Add a new topic as a node linked to its stage with `---`; the grey dots (`j1`, `j2`, …) form the main path, and each dot carries two stages
- Mark it with `:::must`, `:::good` or `:::maybe` to match the legend
- Preview it in the [Mermaid Live Editor](https://mermaid.live/) or in GitHub's Markdown preview
- Open a pull request

You can also:

- Open a pull request with improvements
- Discuss ideas in issues
- Spread the word

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
