# RabbitMQ Demos Plan

## Overview
This document outlines the plan for creating RabbitMQ demonstration projects covering traditional messaging patterns, modern streaming capabilities, and advanced features.

---

## Traditional Messaging Patterns

### 1. Point-to-Point (Work Queues)
- Description: Distributing tasks among workers with load balancing
- Technologies:
- Key concepts: Round-robin dispatch, message acknowledgment, prefetch

### 2. Pub/Sub (Fanout Exchange)
- Description: Broadcasting messages to all subscribers
- Technologies:
- Key concepts: Fanout exchange, temporary queues, binding

### 3. Routing (Direct Exchange)
- Description: Selective message delivery based on routing keys
- Technologies:
- Key concepts: Direct exchange, routing keys, multiple bindings

### 4. Topics (Topic Exchange)
- Description: Pattern-based routing with wildcards
- Technologies:
- Key concepts: Topic exchange, `*` (single word), `#` (zero or more words)

### 5. Headers Exchange
- Description: Routing based on message headers rather than routing key
- Technologies:
- Key concepts: Header matching, x-match (all/any)

### 6. RPC (Request/Reply)
- Description: Synchronous-style request/reply communication
- Technologies:
- Key concepts: Correlation ID, reply-to queue, callback queue

---

## Modern Streaming (RabbitMQ Streams)

### 7. Basic Stream Producer/Consumer
- Description: Kafka-like append-only log with message replay
- Technologies:
- Key concepts: Persistent log, offset tracking, replay from beginning

### 8. Stream with Time-Based Retention
- Description: Retaining messages for configured time periods
- Technologies:
- Key concepts: Retention policies, time-based expiry

### 9. Stream with Multiple Consumers
- Description: Independent consumers reading same stream without message deletion
- Technologies:
- Key concepts: Consumer offsets, independent reading, no competing consumers

### 10. Super Streams (Partitioned Streams)
- Description: Scalable partitioned streams for high throughput
- Technologies:
- Key concepts: Partitioning, ordering guarantees, parallel consumption

---

## Advanced Features

### 11. Dead Letter Queues
- Description: Handling failed/rejected messages
- Technologies:
- Key concepts: DLX (Dead Letter Exchange), message rejection, retry patterns

### 12. Delayed Messages
- Description: Scheduling messages for future delivery
- Technologies:
- Key concepts: Delayed message plugin, TTL, scheduling

### 13. Priority Queues
- Description: Processing messages based on priority levels
- Technologies:
- Key concepts: Priority levels (1-255), x-max-priority

### 14. Quorum Queues
- Description: High availability queues with Raft consensus
- Technologies:
- Key concepts: Replication, leader election, data safety

---

## Notes
- RabbitMQ Streams require version 3.9+
- Streams provide Kafka-like semantics but with simpler operations
- Consider quorum queues for production HA requirements
