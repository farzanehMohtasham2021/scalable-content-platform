# Scalable Content Sharing Platform

## Project Overview
This project is a Scalable Content Sharing Platform where users can create, consume, and share content. The system should scale from 10 to 10 million users, remain fault-tolerant, and maintain high performance under heavy load.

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

---

# نسخه فارسی

## معرفی پروژه
این پروژه یک پلتفرم اشتراک محتوای مقیاس‌پذیر است که به کاربران اجازه می‌دهد محتوا تولید و مصرف کنند. سیستم باید از ۱۰ کاربر تا ۱۰ میلیون کاربر رشد کند و در برابر خطا مقاوم باشد، با عملکرد سریع حتی زیر بار سنگین.

نمونه‌های واقعی: Medium, Twitter (X), Dev.to, Reddit (در سطح مفهومی)

---

## اهداف کلان سیستم

- مقیاس‌پذیری: افزایش کاربر بدون افت عملکرد. مقیاس افقی به جای عمودی
- در دسترس‌بودن: سیستم حتی در صورت خرابی سرور یا دیتابیس باید کار کند
- یکپارچگی داده: انتخاب آگاهانه بین Strong, Eventual, Weak
- کارایی: پاسخ سریع، استفاده هوشمندانه از Cache و CDN

---

## نقش‌ها

- کاربران عادی: ثبت‌نام/ورود، ایجاد محتوا، لایک/کامنت/فالو، دریافت نوتیفیکیشن
- ادمین: مدیریت محتوا، حذف اسپم، مشاهده متریک‌ها، کنترل سلامت سیستم
- سیستم‌های جانبی: سرویس ایمیل، Push notification، CDN، ابزارهای مانیتورینگ

---

## مسئولیت‌های اصلی سیستم

1. مدیریت کاربران
   - ثبت‌نام، ورود، احراز هویت، مدیریت پروفایل، دنبال کردن کاربران
   - چالش‌ها: احراز هویت Stateless، مدیریت session بدون state، امنیت (JWT, Refresh Token)
   - سیستم نباید وابسته به حافظه سرور باشد

2. مدیریت محتوا
   - عملیات CRUD روی محتوا (متن، تصویر، ویدیو)
   - چالش‌ها: حجم زیاد داده، Pagination، Ordering (Newest, Trending)
   - خواندن محتوا باید سریع‌تر از نوشتن باشد

3. تعاملات اجتماعی
   - لایک، کامنت، فالو، اشتراک‌گذاری
   - چالش‌ها: جلوگیری از duplicate likes، شمارش سریع، consistency شمارنده‌ها
   - لایک نباید کل سیستم را قفل کند

4. فید محتوا
   - فید شخصی، فید عمومی، فید ترند
   - چالش‌ها: Fan-out on write vs read، Cache feed، Timeline generation
   - فید باید در کمتر از 100ms آماده شود

5. نوتیفیکیشن
   - رویدادها: لایک، کامنت، فالو، منشن
   - روش‌ها: In-app، Email، Push
   - چالش‌ها: Async processing، Message queue، Retry mechanism
   - نوتیفیکیشن نباید کاربر را بلاک کند

6. کش و کارایی
   - Cache: پروفایل کاربر، پست‌های محبوب، تعداد لایک‌ها
   - چالش‌ها: Cache invalidation, Cache stampede, TTL tuning
   - Cache باید کمک کند، نه دردسر

7. پایگاه‌داده
   - نوع داده‌ها: Transactional، Analytical
   - چالش‌ها: Replication, Sharding, Failover
   - DB گلوگاه اصلی است

8. مقیاس‌پذیری وب‌سرور
   - Stateless web layer، Load balancer، Health checks
   - هر سرور قابل جایگزینی باشد

9. لاگ‌ها و مانیتورینگ
   - لاگ‌ها: Error, Access, Business events
   - متریک‌ها: RPS، Latency، Memory، Queue depth
   - اگر نبینی، نمی‌توانی درستش کنی

10. تحمل خطا
    - سناریوها: DB down, Cache down, Network partition, Partial failure
    - Fail gracefully، نه crash

---

## فناوری‌ها
- Backend: NestJS (Node.js)
- پایگاه‌داده: PostgreSQL / MongoDB (در سطح مفهومی)
- کش: Redis
- Queue / Messaging: RabbitMQ / Kafka
- سایر سرویس‌ها: CDN، ایمیل، Push notifications
