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
flowchart TD
    classDef stage fill:#1f2937,stroke:#1f2937,color:#ffffff,font-weight:bold
    classDef must fill:#ffff66,stroke:#333333,color:#000000
    classDef good fill:#ffcc99,stroke:#333333,color:#000000
    classDef maybe fill:#cccccc,stroke:#333333,color:#000000
    classDef topic fill:#ffffff,stroke:#999999,color:#000000
    classDef endpoint fill:#ffffcc,stroke:#333333,color:#000000,font-weight:bold
    classDef group fill:#f8fafc,stroke:#cbd5e1,color:#0f172a

    start(["Java Developer in 2027"]):::endpoint

    subgraph g1[" "]
        direction LR
        s1["1. Learn the Prerequisites"]:::stage
        s1_Java["Java"]:::must
        s1_Java_Java_CLI["Java CLI"]:::topic
        s1_Java_Variables_constants_types_br_functions_packages["Variables, constants, types,<br/>functions, packages"]:::topic
        s1_Java_Arrays_ArrayList["Arrays & ArrayList"]:::topic
        s1_Java_References_classes_methods["References, classes, methods"]:::topic
        s1_Java_Interfaces["Interfaces"]:::topic
        s1_Java_Threads["Threads"]:::topic
        s1_Java_Exception_handling["Exception handling"]:::topic
        s1_Java_Virtual_threads["Virtual threads"]:::topic
        s1_Gradle_Maven["Gradle / Maven"]:::must
        s1_Gradle_Maven_Dependency_management["Dependency management"]:::topic
        s1_Gradle_Maven_Semantic_versioning["Semantic versioning"]:::topic
        s1_Gradle_Maven_Versions_scripts_repositories["Versions, scripts, repositories"]:::topic
        s1_SQL_fundamentals["SQL fundamentals"]:::must
        s1_SQL_fundamentals_Basic_SQL_syntax["Basic SQL syntax"]:::topic
        s1 --- s1_Java
        s1_Java --- s1_Java_Java_CLI
        s1_Java --- s1_Java_Variables_constants_types_br_functions_packages
        s1_Java --- s1_Java_Arrays_ArrayList
        s1_Java --- s1_Java_References_classes_methods
        s1_Java --- s1_Java_Interfaces
        s1_Java --- s1_Java_Threads
        s1_Java --- s1_Java_Exception_handling
        s1_Java --- s1_Java_Virtual_threads
        s1 --- s1_Gradle_Maven
        s1_Gradle_Maven --- s1_Gradle_Maven_Dependency_management
        s1_Gradle_Maven --- s1_Gradle_Maven_Semantic_versioning
        s1_Gradle_Maven --- s1_Gradle_Maven_Versions_scripts_repositories
        s1 --- s1_SQL_fundamentals
        s1_SQL_fundamentals --- s1_SQL_fundamentals_Basic_SQL_syntax
    end

    subgraph g2[" "]
        direction LR
        s2["2. General Development Skills"]:::stage
        s2_Git["Git"]:::topic
        s2_HTTP_HTTPS["HTTP / HTTPS"]:::topic
        s2_Data_structures_algorithms["Data structures & algorithms"]:::topic
        s2_Scrum_Kanban_etc["Scrum, Kanban, etc."]:::topic
        s2_Basic_auth_OAuth_JWT["Basic auth, OAuth, JWT"]:::topic
        s2_SOLID_YAGNI_KISS_DRY["SOLID, YAGNI, KISS, DRY"]:::topic
        s2 --- s2_Git
        s2 --- s2_HTTP_HTTPS
        s2 --- s2_Data_structures_algorithms
        s2 --- s2_Scrum_Kanban_etc
        s2 --- s2_Basic_auth_OAuth_JWT
        s2 --- s2_SOLID_YAGNI_KISS_DRY
    end

    subgraph g3[" "]
        direction LR
        s3["3. CLI"]:::stage
        s3_JCommander["JCommander"]:::must
        s3_airline["airline"]:::good
        s3 --- s3_JCommander
        s3 --- s3_airline
    end

    subgraph g4[" "]
        direction LR
        s4["4. Web Frameworks + Routers"]:::stage
        s4_Spring["Spring"]:::must
        s4_Helidon["Helidon"]:::must
        s4_Spark["Spark"]:::good
        s4_Dropwizard["Dropwizard"]:::good
        s4_NanoHTTPD["NanoHTTPD"]:::good
        s4 --- s4_Spring
        s4 --- s4_Helidon
        s4 --- s4_Spark
        s4 --- s4_Dropwizard
        s4 --- s4_NanoHTTPD
    end

    subgraph g5[" "]
        direction LR
        s5["5. Databases"]:::stage
        s5_Relational["Relational"]:::must
        s5_Relational_PostgreSQL["PostgreSQL"]:::must
        s5_Relational_SQL_Server["SQL Server"]:::good
        s5_Relational_MySQL["MySQL"]:::good
        s5_Relational_MariaDB["MariaDB"]:::maybe
        s5_Cloud_Databases["Cloud Databases"]:::good
        s5_Cloud_Databases_Azure_CosmosDB["Azure CosmosDB"]:::must
        s5_Cloud_Databases_Amazon_DynamoDB["Amazon DynamoDB"]:::good
        s5_Search_Engines["Search Engines"]:::good
        s5_Search_Engines_Elasticsearch["Elasticsearch"]:::must
        s5_Search_Engines_OpenSearch["OpenSearch"]:::good
        s5_Search_Engines_Algolia["Algolia"]:::maybe
        s5_NoSQL["NoSQL"]:::good
        s5_NoSQL_MongoDB["MongoDB"]:::must
        s5_NoSQL_Redis["Redis"]:::must
        s5_NoSQL_Apache_Cassandra["Apache Cassandra"]:::must
        s5_NoSQL_Weaviate["Weaviate"]:::must
        s5_NoSQL_ClickHouse["ClickHouse"]:::good
        s5_NoSQL_InfluxDB["InfluxDB"]:::good
        s5_NoSQL_CouchDB["CouchDB"]:::maybe
        s5_Database_Clients["Database Clients"]:::good
        s5_Database_Clients_Rida["Rida"]:::good
        s5 --- s5_Relational
        s5_Relational --- s5_Relational_PostgreSQL
        s5_Relational --- s5_Relational_SQL_Server
        s5_Relational --- s5_Relational_MySQL
        s5_Relational --- s5_Relational_MariaDB
        s5 --- s5_Cloud_Databases
        s5_Cloud_Databases --- s5_Cloud_Databases_Azure_CosmosDB
        s5_Cloud_Databases --- s5_Cloud_Databases_Amazon_DynamoDB
        s5 --- s5_Search_Engines
        s5_Search_Engines --- s5_Search_Engines_Elasticsearch
        s5_Search_Engines --- s5_Search_Engines_OpenSearch
        s5_Search_Engines --- s5_Search_Engines_Algolia
        s5 --- s5_NoSQL
        s5_NoSQL --- s5_NoSQL_MongoDB
        s5_NoSQL --- s5_NoSQL_Redis
        s5_NoSQL --- s5_NoSQL_Apache_Cassandra
        s5_NoSQL --- s5_NoSQL_Weaviate
        s5_NoSQL --- s5_NoSQL_ClickHouse
        s5_NoSQL --- s5_NoSQL_InfluxDB
        s5_NoSQL --- s5_NoSQL_CouchDB
        s5 --- s5_Database_Clients
        s5_Database_Clients --- s5_Database_Clients_Rida
    end

    subgraph g6[" "]
        direction LR
        s6["6. ORMs"]:::stage
        s6_Hibernate["Hibernate"]:::must
        s6_Ebean["Ebean"]:::good
        s6 --- s6_Hibernate
        s6 --- s6_Ebean
    end

    subgraph g7[" "]
        direction LR
        s7["7. Caching"]:::stage
        s7_Caffeine["Caffeine"]:::must
        s7_Distributed_Cache["Distributed Cache"]:::must
        s7_Distributed_Cache_Java_Redis["Java-Redis"]:::must
        s7_Distributed_Cache_Java_Memcached["Java-Memcached"]:::good
        s7 --- s7_Caffeine
        s7 --- s7_Distributed_Cache
        s7_Distributed_Cache --- s7_Distributed_Cache_Java_Redis
        s7_Distributed_Cache --- s7_Distributed_Cache_Java_Memcached
    end

    subgraph g8[" "]
        direction LR
        s8["8. Logging"]:::stage
        s8_Log_Frameworks["Log Frameworks"]:::must
        s8_Log_Frameworks_log4j["log4j"]:::must
        s8_Log_Frameworks_TinyLog["TinyLog"]:::good
        s8_Log_Frameworks_Zap["Zap"]:::maybe
        s8_Log_Management_System["Log Management System"]:::good
        s8_Log_Management_System_ELK_Stack["ELK Stack"]:::must
        s8_Log_Management_System_Sentry_io["Sentry.io"]:::good
        s8_Log_Management_System_Loggly["Loggly"]:::maybe
        s8 --- s8_Log_Frameworks
        s8_Log_Frameworks --- s8_Log_Frameworks_log4j
        s8_Log_Frameworks --- s8_Log_Frameworks_TinyLog
        s8_Log_Frameworks --- s8_Log_Frameworks_Zap
        s8 --- s8_Log_Management_System
        s8_Log_Management_System --- s8_Log_Management_System_ELK_Stack
        s8_Log_Management_System --- s8_Log_Management_System_Sentry_io
        s8_Log_Management_System --- s8_Log_Management_System_Loggly
    end

    subgraph g9[" "]
        direction LR
        s9["9. Real-Time Communication"]:::stage
        s9_Atmosphere["Atmosphere"]:::must
        s9_Webbit["Webbit"]:::must
        s9 --- s9_Atmosphere
        s9 --- s9_Webbit
    end

    subgraph g10[" "]
        direction LR
        s10["10. API Clients"]:::stage
        s10_REST["REST"]:::must
        s10_REST_OkHttp["OkHttp"]:::must
        s10_REST_Retrofit["Retrofit"]:::good
        s10_GraphQL["GraphQL"]:::good
        s10 --- s10_REST
        s10_REST --- s10_REST_OkHttp
        s10_REST --- s10_REST_Retrofit
        s10 --- s10_GraphQL
    end

    subgraph g11[" "]
        direction LR
        s11["11. Good to Know Libraries"]:::stage
        s11_Bean_Validation["Bean Validation"]:::good
        s11_Bouncy_Castle["Bouncy Castle"]:::good
        s11_Gson["Gson"]:::good
        s11_Apache_Shiro["Apache Shiro"]:::good
        s11_RxJava["RxJava"]:::good
        s11 --- s11_Bean_Validation
        s11 --- s11_Bouncy_Castle
        s11 --- s11_Gson
        s11 --- s11_Apache_Shiro
        s11 --- s11_RxJava
    end

    subgraph g12[" "]
        direction LR
        s12["12. Testing"]:::stage
        s12_Unit_Testing["Unit Testing"]:::must
        s12_Unit_Testing_Frameworks["Frameworks"]:::must
        s12_Unit_Testing_Frameworks_JUnit["JUnit"]:::must
        s12_Unit_Testing_Frameworks_Citrus_Framework["Citrus Framework"]:::good
        s12_Unit_Testing_Mocking["Mocking"]:::must
        s12_Unit_Testing_Mocking_Mockito["Mockito"]:::good
        s12_Unit_Testing_Assertion["Assertion"]:::must
        s12_Unit_Testing_Assertion_AssertJ["AssertJ"]:::good
        s12_Integration_Testing["Integration Testing"]:::good
        s12_Integration_Testing_WireMock["WireMock"]:::must
        s12_E2E_Testing["E2E Testing"]:::good
        s12_E2E_Testing_Testcontainers["Testcontainers"]:::must
        s12_E2E_Testing_Selenium["Selenium"]:::good
        s12 --- s12_Unit_Testing
        s12_Unit_Testing --- s12_Unit_Testing_Frameworks
        s12_Unit_Testing_Frameworks --- s12_Unit_Testing_Frameworks_JUnit
        s12_Unit_Testing_Frameworks --- s12_Unit_Testing_Frameworks_Citrus_Framework
        s12_Unit_Testing --- s12_Unit_Testing_Mocking
        s12_Unit_Testing_Mocking --- s12_Unit_Testing_Mocking_Mockito
        s12_Unit_Testing --- s12_Unit_Testing_Assertion
        s12_Unit_Testing_Assertion --- s12_Unit_Testing_Assertion_AssertJ
        s12 --- s12_Integration_Testing
        s12_Integration_Testing --- s12_Integration_Testing_WireMock
        s12 --- s12_E2E_Testing
        s12_E2E_Testing --- s12_E2E_Testing_Testcontainers
        s12_E2E_Testing --- s12_E2E_Testing_Selenium
    end

    subgraph g13[" "]
        direction LR
        s13["13. Task Scheduling"]:::stage
        s13_cron_utils["cron-utils"]:::must
        s13_Aurora["Aurora"]:::good
        s13 --- s13_cron_utils
        s13 --- s13_Aurora
    end

    subgraph g14[" "]
        direction LR
        s14["14. AI / LLM"]:::stage
        s14_LangChain4j["LangChain4j"]:::must
        s14_LangGraph4j["LangGraph4j"]:::must
        s14 --- s14_LangChain4j
        s14 --- s14_LangGraph4j
    end

    subgraph g15[" "]
        direction LR
        s15["15. Microservices"]:::stage
        s15_Message_Broker["Message Broker"]:::must
        s15_Message_Broker_RabbitMQ["RabbitMQ"]:::must
        s15_Message_Broker_Apache_Kafka["Apache Kafka"]:::good
        s15_Message_Broker_ActiveMQ["ActiveMQ"]:::maybe
        s15_Message_Broker_Apache_Pulsar["Apache Pulsar"]:::maybe
        s15_Message_Bus["Message Bus"]:::good
        s15_Message_Bus_MBassador["MBassador"]:::maybe
        s15_Frameworks["Frameworks"]:::good
        s15_Frameworks_Apollo["Apollo"]:::must
        s15_Frameworks_Micronaut["Micronaut"]:::must
        s15_RPC["RPC"]:::must
        s15_RPC_Protocol_Buffers["Protocol Buffers"]:::must
        s15_RPC_gRPC_Java["gRPC-Java"]:::must
        s15_RPC_Thrift["Thrift"]:::must
        s15_Workflow_Engine["Workflow Engine"]:::must
        s15_Workflow_Engine_Temporal["Temporal"]:::must
        s15 --- s15_Message_Broker
        s15_Message_Broker --- s15_Message_Broker_RabbitMQ
        s15_Message_Broker --- s15_Message_Broker_Apache_Kafka
        s15_Message_Broker --- s15_Message_Broker_ActiveMQ
        s15_Message_Broker --- s15_Message_Broker_Apache_Pulsar
        s15 --- s15_Message_Bus
        s15_Message_Bus --- s15_Message_Bus_MBassador
        s15 --- s15_Frameworks
        s15_Frameworks --- s15_Frameworks_Apollo
        s15_Frameworks --- s15_Frameworks_Micronaut
        s15 --- s15_RPC
        s15_RPC --- s15_RPC_Protocol_Buffers
        s15_RPC --- s15_RPC_gRPC_Java
        s15_RPC --- s15_RPC_Thrift
        s15 --- s15_Workflow_Engine
        s15_Workflow_Engine --- s15_Workflow_Engine_Temporal
    end

    subgraph g16[" "]
        direction LR
        s16["16. Java Patterns"]:::stage
        s16_Creational["Creational"]:::good
        s16_Structural["Structural"]:::good
        s16_Behavioral["Behavioral"]:::good
        s16_Synchronization["Synchronization"]:::good
        s16_Concurrency["Concurrency"]:::good
        s16_Messaging["Messaging"]:::good
        s16_Stability["Stability"]:::good
        s16_Lock["Lock"]:::good
        s16 --- s16_Creational
        s16 --- s16_Structural
        s16 --- s16_Behavioral
        s16 --- s16_Synchronization
        s16 --- s16_Concurrency
        s16 --- s16_Messaging
        s16 --- s16_Stability
        s16 --- s16_Lock
    end

    finish(["Keep learning :)"]):::endpoint

    start ==> g1 ==> g2 ==> g3 ==> g4 ==> g5 ==> g6 ==> g7 ==> g8 ==> g9 ==> g10 ==> g11 ==> g12 ==> g13 ==> g14 ==> g15 ==> g16 ==> finish
    class g1,g2,g3,g4,g5,g6,g7,g8,g9,g10,g11,g12,g13,g14,g15,g16 group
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

   - [Java](https://www.java.com/en/download/)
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

   1. [args4j](http://args4j.kohsuke.org/)
   2. [JCommander](http://jcommander.org/)
   3. [airline](https://github.com/airlift/airline)

4. Web Frameworks + Routers

   1. [Spring](https://spring.io/)
   2. [helidon](https://helidon.io)
   3. [Spark](http://sparkjava.com/)
   4. [dropwizard](https://www.dropwizard.io/en/stable/)
   5. [nanohttpd](https://github.com/NanoHttpd/nanohttpd)
   6. [Vertx](https://vertx.io/)

5. Databases

   1. Relational
      1. [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2017)
      2. [PostgreSQL](https://www.postgresql.org/)
      3. [MariaDB](https://mariadb.org/)
      4. [MySQL](https://www.mysql.com/)
      5. [Oracle](https://www.oracle.com/database/)

   2. Cloud Databases
      - [CosmosDB](https://docs.microsoft.com/en-us/azure/cosmos-db)
      - [DynamoDB](https://aws.amazon.com/dynamodb/)

   3. Search Engines
      - [ElasticSearch](https://www.elastic.co/)
      - [Opensearch](https://opensearch.org/)
      - [Algolia](https://www.algolia.com/)

   4. NoSQL
      - [MongoDB](https://www.mongodb.com/)
      - [Redis](https://redis.io/)
      - [Apache Cassandra](http://cassandra.apache.org/)
      - [Clickhouse](https://clickhouse.com/)
      - [InfluxDB](https://www.influxdata.com/)
      - [CouchDB](http://couchdb.apache.org/)
      - [Weaviate](https://weaviate.io)

   5. Database Clients
      - [Rida](https://rida.suberahq.com?utm_source=github&utm_medium=java-developer-roadmap&utm_campaign=edition-2027) - AI-native, keyboard-first desktop client for PostgreSQL, MySQL, MariaDB, SQL Server, ClickHouse, MongoDB, Redis, Weaviate and SQLite

6. ORMs

   1. [Hibernate](https://hibernate.org/)
   2. [Ebean](https://ebean.io/)

7. Caching

   1. [Caffeine](https://github.com/ben-manes/caffeine)
   2. [EHCache](http://www.ehcache.org/)
   3. [Cache2k](https://cache2k.org/)
   4. Distributed Cache
      1. [Java-Redis](https://github.com/xetorthio/jedis)
      2. [Java-Memcached](https://redislabs.com/lp/memcached-java/)
      3. [Infinispan](http://infinispan.org/)

8. Logging

   1. Log Frameworks
      - [Zap](https://github.com/uber-Java/zap)
      - [TinyLog](http://www.tinylog.org/)
      - [log4j](https://logging.apache.org/log4j)

   2. Log Management System
      - [ELK Stack](https://www.elastic.co/what-is/elk-stack)
      - [Sentry.io](http://sentry.io)
      - [Loggly.com](https://loggly.com)
      - [Tracer](https://github.com/zalando/tracer)

9. Real-Time Communication

   1. [Socket.IO](https://socket.io/)
   2. [atmosphere](https://github.com/Atmosphere/atmosphere)
   3. [webbit](https://github.com/webbit/webbit)

10. API Clients

   1. REST
      - [okhttp](https://square.github.io/okhttp/)
      - [retrofit](https://square.github.io/retrofit/)

   2. [GraphQL](https://graphql.org/)

11. Good to Know

   - [Beanvalidation](https://beanvalidation.org/)
   - [bouncycastle](https://www.bouncycastle.org/java.html)
   - [gson](https://github.com/google/gson)
   - [Apache Shiro](https://shiro.apache.org/)
   - [JJWT](https://github.com/jwtk/jjwt)
   - [RxJava](https://github.com/ReactiveX/RxJava)
   - [Quarkus](https://quarkus.io/)

12. Testing

   1. Unit, Behavior, Integration, Load Testing
      - [JUnit](http://junit.org/)
      - [JMeter](https://jmeter.apache.org/)
      - [CitrusFramework](https://citrusframework.org/)
      - [Gatling](https://gatling.io/)
      - [Tsung](http://tsung.erlang-projects.org/)
      - [Mockito](https://site.mockito.org/)
      - [Assertj](https://joel-costigliola.github.io/assertj)

   2. E2E Testing
      - [Selenium](https://github.com/tebeka/selenium)
      - [Wiremock](https://wiremock.org/)
      - [Testcontainers](https://testcontainers.com/)

13. Task Scheduling

   - [Aurora](https://aurora.apache.org/)
   - [elasticjob](https://github.com/elasticjob/elastic-job-lite)
   - [Sundial](https://github.com/knowm/Sundial)
   - [cron-utils](https://github.com/jmrozanec/cron-utils)

14. AI/ML/LLM

   - [langchain4j](https://github.com/langchain4j/langchain4j)
   - [langgraph4j](https://github.com/langgraph4j/langgraph4j)

15. MicroServices

   1. Message-Broker
      - [RabbitMQ](https://www.rabbitmq.com/)
      - [Apache Kafka](https://kafka.apache.org/)
      - [ActiveMQ](https://github.com/apache/activemq)
      - [Apache Pulsar](https://pulsar.apache.org/)

   2. Message-Bus
      - [mbassador](https://github.com/bennidi/mbassador)
      - [rmq](https://github.com/xetorthio/rmq)

   3. Frameworks
      - [Apollo](https://spotify.github.io/apollo/)
      - [lagom-framework](https://www.lightbend.com/lagom-framework)
      - [micronaut](https://micronaut.io/)
      - [eureka](https://github.com/Netflix/eureka)
      - [helidon](https://helidon.io/#/)
      - [armeria](https://github.com/line/armeria)

   4. RPC
      - [Protocol Buffers](https://github.com/protocolbuffers/protobuf)
      - [gRPC-Java](https://github.com/grpc/grpc-java)
      - [thrift](https://thrift.apache.org/)

   5. Workflow Engine
      - [Temporal](https://temporal.io)

16. [Java-Patterns](https://github.com/iluwatar/java-design-patterns)

## Wrap Up

If you think the roadmap can be improved, please open a PR with any updates or submit an issue.

I will continue improving this roadmap, so you might want to star the repository and revisit it as the Java ecosystem evolves.

Idea from: [Golang Developer Roadmap](https://github.com/Alikhll/golang-developer-roadmap)

## Contribution

The roadmap is a [Mermaid](https://mermaid.js.org/) flowchart written directly in this README, and GitHub renders it for you.

To modify it:

- Edit the `mermaid` code block in the [Roadmap](#roadmap) section
- Add a node inside the right section's `subgraph` and connect it with `---` to its parent
- Mark it with `:::must`, `:::good` or `:::maybe` to match the legend
- Preview it in the [Mermaid Live Editor](https://mermaid.live/) or in GitHub's Markdown preview
- Open a pull request

You can also:

- Open a pull request with improvements
- Discuss ideas in issues
- Spread the word

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
