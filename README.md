# Networked Software for Distributed Systems (NSDS)

Lab exercises and evaluation solutions for the **Networked Software for Distributed Systems (NSDS)** course at Politecnico di Milano.

## Repository Structure

- `akka/`
  - `akka-nsds/`: Introductory Akka Typed/Classic Java exercises covering actor messaging (`com.messages`), counter with message stashing (`com.counter`), contact list (`com.contactlist`), and fault tolerance supervision strategies (`com.faultTolerance.counter`).
  - `akka_eval/`: 2024 Akka evaluation lab (`KeepAway` ball-passing actor ring with resting thresholds and stashing).
- `kafka/`
  - `NSDS_kafka_lab_solutions/`: Apache Kafka lab exercises (topic management, producers, consumers, and atomic forwarding).
  - `NSDS_kafka_eval_solutions/`: Kafka evaluation reference solutions (`AtMostOncePrinter`, `PopularTopicConsumer`, `Producer`).
  - `NSDS24_kafka_eval/`: 2024 Kafka evaluation implementation.
- `spark/`
  - `NSDS_spark_lab/`: Apache Spark Java lab exercises (`Bank`, `Cities`, `EventEnrichment`, `FriendsComputation`, and `Lab2023`) with sample CSV datasets.

## Requirements

- Java 8+ (Temurin 17 configured in `.idea/misc.xml`)
- Apache Maven (`pom.xml` in each subproject)
