<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# NodeMesh-3
## Break a Distributed System on Purpose

**Project Link:** [View Project](https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0)

**Author:** Raghav Mathur

---

![](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_ris7uz4u)

## Project Overview: Exploring the CAP Theorem

### Goals and motivation

A distributed key-value store consisting of 3 Flask nodes running in Docker containers, connected on a shared network with configurable consistency and availability modes.\
The objective is to:\
\- Observe Firsthand evidence of the CAP theorem by observing how a network partition forces a choice between consistency and availability.\
\- A clear mental model of CP vs AP systems that maps to real-world databases like PostgreSQL and Cassandra.

## Building the Distributed Node and Cluster

### Setting up the project

Every distributed system starts with a single node that knows how to store data and talk to its peers. We will build that node as a Flask application, then package it into a Docker container to run three identical copies on one machine. The node will support two operating modes: CP (consistency-first) and AP (availability-first).

![Building the Distributed Node and Cluster](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_4yjkejh9)

### Project files and their roles

App.py: serves the main logic for the application\
requirement.txt: list the required dependencies\
Dockerfile: build individual image of the 3 nodes\
docker-compose.yaml: manages the application containers

## Launching the Cluster and Verifying Replication

### Normal operation goals

Launching all three nodes to test a healthy distributed system with no network failure.

![Launching the Cluster and Verifying Replication](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_9897rzta)

### Consistency before any partition

In CP mode, writes to node1 are replicated to all other nodes before node 1 commits the write. The CAP theorem doesn't force a trade-off yet because network partitions have not been introduced yet.

## Simulating a Network Partition in CP Mode

### Partition simulation approach

Simulating nework partitions to observe CAP theorem in practice.

![Simulating a Network Partition in CP Mode](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_tl0ju0r5)

### Why CP mode rejects writes

Node1 rejected the write because in CP mode system prioritizes consistency across all nodes.

## Observing Split-Brain in AP Mode

### Switching to AP mode

Flipping all three nodes into AP mode and running the same partition experiment. This time writes will succeed even when a node is unreachable. The price is called a split-brain: different nodes ending up with different data for the same key.

### CP vs AP trade-offs explained

In CP mode the system prioritized consistency while refusing service in case of a network partition while in AP mode the system prioritizes service but causes split brain condition where one or more services end up with separate or stale values.

## Implementing Conflict Resolution with Last-Write-Wins

![Implementing Conflict Resolution with Last-Write-Wins](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_pfapdzbj)

### Trade-offs of eventual consistency

Last-write-wins resolves conflicts by each node fetching data from its peers  and updating it values by comparing timestamps for each key and keeping the most recent value.

## Reflections and Key Takeaways

### Tools and concepts mastered

Key tools:\
\- python flask\
\- docker \
Key concepts:\
\- CAP theorem\
\- CP and AP partitions\
\- 3 node distributed system\
\- Last-Write wins strategy for consistency across nodes after partitions

### Time and challenges

Time to complete: approximately 1 hours\
The most challenging part was understanding how conflict resolution works in distributed architecture.

### Looking ahead

I did this project today to learn how distributed system handle CAP theorem in practice. Another skill I want to learn is stream and batch data processing in distributed systems by warehousing.
