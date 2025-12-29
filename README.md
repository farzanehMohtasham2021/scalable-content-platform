# Scalable Content Sharing Platform

## Project Overview
This project is a **Scalable Content Sharing Platform** built with NestJS where users can create, consume, and share content. The system should scale from 10 to 10 million users, remain fault-tolerant, and maintain high performance under heavy load.

Real-world Examples: Medium, Twitter (X), Dev.to, Reddit (conceptually)

---

## System Goals

- Scalability: Handle increasing users without performance drop. Horizontal scaling preferred.
- Availability: System works even if a server or database fails.
- Consistency: Choose appropriately between Strong, Eventual, Weak consistency.
- Performance: Low latency response with smart use of Cache & CDN.

---

## Actors

- Regular Users: Sign up/login, create content, like/comment/follow, receive notifications.
- Admin: Manage content, remove spam, monitor metrics, maintain system health.
- External Services: Email service, Push notification service, CDN, Monitoring tools.

---

## Core Responsibilities

1. User Management
   - Sign up, login, authentication, profile management, follow other users
   - Challenges: Stateless authentication, session management, security (JWT, Refresh Token)
   - System should be stateless

2. Content Management
   - CRUD operations for content (text, image, video conceptual)
   - Challenges: Large data volume, Pagination, Ordering (Newest, Trending)
   - Reads should be faster than writes

3. Social Interactions
   - Like, Comment, Follow, Share
   - Challenges: Prevent duplicate likes, fast counting, consistency of counters
   - Likes should not block the system

4. Feed System
   - Personal feed, Public feed, Trending feed
   - Challenges: Fan-out on write vs read, Cache feed, Timeline generation
   - Feed should load <100ms

5. Notification System
   - Events: Like, Comment, Follow, Mention
   - Delivery: In-app, Email, Push
   - Challenges: Async processing, Message queue, Retry mechanism
   - Notifications should be non-blocking

6. Cache & Performance
   - Cache: User profiles, popular posts, like counts
   - Challenges: Cache invalidation, Cache stampede, TTL tuning
   - Cache should help, not hinder

7. Database Layer
   - Data types: Transactional, Analytical
   - Challenges: Replication, Sharding, Failover
   - DB is the main bottleneck

8. Web Server Scalability
   - Stateless web layer, Load balancer, Health checks
   - Each server should be replaceable

9. Logging & Monitoring
   - Logs: Error, Access, Business events
   - Metrics: RPS, Latency, Memory, Queue depth
   - You can’t fix what you don’t monitor

10. Fault Tolerance
    - Scenarios: DB down, Cache down, Network partition, Partial failure
    - System should fail gracefully, not crash

---

## Tech Stack

- Backend: NestJS (Node.js)
- Database: PostgreSQL / MongoDB (conceptual)
- Cache: Redis
- Queue / Messaging: RabbitMQ / Kafka
- Other Services: CDN, Email, Push notifications

