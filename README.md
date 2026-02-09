# Kafka Docker Setup

This project provides a simple Docker Compose setup for running Apache Kafka and Zookeeper.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1.  Start the services:
    ```bash
    docker-compose up -d
    ```

2.  Check the status:
    ```bash
    docker-compose ps
    ```

3.  View logs:
    ```bash
    docker-compose logs -f
    ```

4.  Stop the services:
    ```bash
    docker-compose down
    ```

## Connectivity

- **Zookeeper**: `localhost:2181`
- **Kafka**: `localhost:9092` (accessible from host)
- **Kafka (Internal)**: `kafka:29092` (accessible from other containers in the network)

## Data Persistence

The following directories are mapped to persist data:
- `./zookeeper_data`: Zookeeper data
- `./zookeeper_log`: Zookeeper logs
- `./kafka_data`: Kafka data and logs

## Testing

You can test the installation using `kcat` (formerly `kafkacat`) or by exec-ing into the kafka container.

**Create a topic:**
```bash
docker exec kafka kafka-topics --create --topic test-topic --bootstrap-server kafka:29092 --partitions 1 --replication-factor 1
```

**Produce messages:**
```bash
docker exec -it kafka kafka-console-producer --topic test-topic --bootstrap-server kafka:29092
```

**Consume messages:**
```bash
docker exec -it kafka kafka-console-consumer --topic test-topic --from-beginning --bootstrap-server kafka:29092
```

## Core Concepts

### 1. The Core Components
Think of Kafka as a giant, highly reliable "commit log" for events.

*   **Topic**: A category or feed name where records are stored (e.g., `test-topic`). *Analogy: A folder in a file system.*
*   **Producer**: An application that writes events to a topic. *Analogy: A writer adding files to that folder.*
*   **Consumer**: An application that reads events from a topic. *Analogy: A reader opening and processing files.*
*   **Broker**: A single Kafka server. (The `kafka` service in `docker-compose.yml`).

### 2. Partitions & Consumer Groups
This is the "Secret Sauce" for scalability.

*   **Partitions**: A topic is split into parts (Partitions 0, 1, 2...). This allows multiple consumers to read from different parts of the same topic simultaneously.
*   **Consumer Groups**: A team of consumers working together. Kafka distributes the partitions among the members of the group. If one consumer fails, Kafka "rebalances" the work to the others.

### 3. Key Features
*   **Persistence**: Messages are stored on disk and can be replayed.
*   **Decoupling**: Producers and Consumers don't need to know about each other.
*   **High Throughput**: Designed for massive data ingestion.

### 4. Setup Visualization
```mermaid
graph LR
    subgraph "Your Laptop (Docker Host)"
        P[Producer Code] -- Writes --> K
        C[Consumer Code] -- Reads --> K
    end

    subgraph "Docker Network"
        Z[Zookeeper] -- Manages --> K
        subgraph "Kafka Service (Broker)"
            K[Kafka Broker]
            T[Topic: test-topic]
            Part[Partition 0]
        end
    end
    
    K -- Stores Data in --> Part
```

### 5. Hands-on Example: Partitions & Consumer Groups

Let's see the "Secret Sauce" in action. We will create a topic with **3 partitions** and run **2 consumers** in the same group.

**1. Create a Topic with 3 Partitions**
```bash
docker exec kafka kafka-topics --create --topic scalable-topic --bootstrap-server kafka:29092 --partitions 3 --replication-factor 1
```

**2. Start Consumer A (Terminal 1)**
This consumer joins group `my-group`.
```bash
docker exec -it kafka kafka-console-consumer --topic scalable-topic --bootstrap-server kafka:29092 --group my-group --property print.partition=true
```
*Note: Initially, Consumer A reads from all 3 partitions (0, 1, 2).*

**3. Start Consumer B (Terminal 2)**
Open a new terminal and run the exact same command (joining the *same* group `my-group`).
```bash
docker exec -it kafka kafka-console-consumer --topic scalable-topic --bootstrap-server kafka:29092 --group my-group --property print.partition=true
```
*Observe: Kafka "rebalances". Now Consumer A might own Partition 0 & 1, while Consumer B owns Partition 2.*

**4. Produce Messages (Terminal 3)**
Generate messages to see which consumer picks them up.
```bash
docker exec -it kafka kafka-console-producer --topic scalable-topic --bootstrap-server kafka:29092
```
Type messages:
> hello
> world
> test
> scalablity

**Result**: You will see the messages split between Terminal 1 and Terminal 2. This is parallel processing!

### 6. Example Visualization

Here is how the 3 partitions are distributed between the 2 consumers in the `my-group` group:

```mermaid
graph TD
    subgraph "Kafka Topic: scalable-topic"
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
    end

    subgraph "Consumer Group: my-group"
        C1[Consumer A]
        C2[Consumer B]
    end

    P0 -- Consumed by --> C1
    P1 -- Consumed by --> C1
    P2 -- Consumed by --> C2
    
    style C1 fill:#f9f,stroke:#333,stroke-width:2px
    style C2 fill:#bbf,stroke:#333,stroke-width:2px
```
*Note: Kafka decides the exact distribution. It might split 2-1 or 1-2, but all partitions will be covered.*
