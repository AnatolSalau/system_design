# System Design Plan

Two videos are the guides: [System Design for Beginners (2026)](https://www.youtube.com/watch?v=SE2KF-vxvS0), then [System Design Interview Prep for Beginners](https://www.youtube.com/watch?v=oz5c88cO5P8).

After the interview frame, each part is one app. That is the app to dig into for the patterns in that table.

## 1. Interview frame

No product. The same six steps run on every app after this.

| # | Pattern | Watch |
| ---: | --- | --- |
| 1 | Six-step framework | [05:18](https://www.youtube.com/watch?v=oz5c88cO5P8&t=318s) |
| 2 | Questions that change the design | [08:19](https://www.youtube.com/watch?v=oz5c88cO5P8&t=499s) |

## 2. Instagram

Early Instagram is the photo app: stateless servers, PostgreSQL, Redis, S3, and a CDN. Dig deeper: [Instagram system design](https://howdatabaseswork.com/system-design/instagram/).

| # | Pattern | Watch |
| ---: | --- | --- |
| 3 | One server and the three failures | [00:00](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=0s) |
| 4 | High-level vs low-level | [05:37](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=337s) |
| 5 | Functional vs non-functional | [08:56](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=536s) |
| 6 | Five questions before any box | [12:20](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=740s) |
| 7 | Monolith vs microservices | [17:30](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=1050s) |
| 8 | Vertical vs horizontal scaling | [21:24](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=1284s) |
| 9 | DNS, HTTPS, latency, bandwidth | [25:48](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=1548s) |
| 10 | Load balancer | [29:44](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=1784s) |
| 11 | Stateless vs stateful | [35:40](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=2140s) |
| 12 | Data model from access patterns | [43:49](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=2629s) |
| 13 | SQL vs NoSQL | [50:43](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=3043s) |
| 14 | Indexes | [57:15](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=3435s) |
| 15 | Cache | [1:02:22](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=3742s) |
| 16 | Cache consistency | [1:11:21](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=4281s) |
| 17 | Replication, consistency, backups | [1:13:01](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=4381s) |
| 18 | Sharding | [1:19:34](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=4774s) |

## 3. Bitly

A short link that redirects. Dig deeper: [Bitly system design](https://www.educative.io/blog/bitly-system-design).

| # | Pattern | Watch |
| ---: | --- | --- |
| 19 | Read-heavy path and hot key | [14:50](https://www.youtube.com/watch?v=oz5c88cO5P8&t=890s) |
| 20 | Unique short codes | [14:50](https://www.youtube.com/watch?v=oz5c88cO5P8&t=890s) |
| 21 | 301 vs 302 | [14:50](https://www.youtube.com/watch?v=oz5c88cO5P8&t=890s) |

## 4. Stripe

The API in front of payments. Dig deeper: [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters).

| # | Pattern | Watch |
| ---: | --- | --- |
| 22 | Rate limit at the front door | [43:28](https://www.youtube.com/watch?v=oz5c88cO5P8&t=2608s) |
| 23 | Fixed window, sliding log, token bucket | [43:28](https://www.youtube.com/watch?v=oz5c88cO5P8&t=2608s) |
| 24 | Shared atomic count | [43:28](https://www.youtube.com/watch?v=oz5c88cO5P8&t=2608s) |
| 25 | Fail open vs fail closed | [43:28](https://www.youtube.com/watch?v=oz5c88cO5P8&t=2608s) |

## 5. Uber

Trip and promo pushes. Dig deeper: [Uber's real-time push platform](https://www.uber.com/en-BE/blog/real-time-push-platform/).

| # | Pattern | Watch |
| ---: | --- | --- |
| 26 | Accept now, send later | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |
| 27 | Durable queue and workers | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |
| 28 | One queue per channel, fan-out | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |
| 29 | Backoff, dead letter, circuit breaker | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |
| 30 | At-least-once and idempotency | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |
| 31 | One source of truth (outbox) | [1:14:15](https://www.youtube.com/watch?v=oz5c88cO5P8&t=4455s) |

## 6. Twitter

The home timeline. The same design is the Instagram, Facebook, or X feed. Dig deeper: [Twitter hybrid fan-out](https://vinay-p-singh.github.io/system-design-zth/case-studies/p3-fan-out-01-twitter-hybrid-fanout/).

| # | Pattern | Watch |
| ---: | --- | --- |
| 32 | Fan-out on read, on write, hybrid | [1:58:00](https://www.youtube.com/watch?v=oz5c88cO5P8&t=7080s) |
| 33 | Feed list cache and post cache | [1:58:00](https://www.youtube.com/watch?v=oz5c88cO5P8&t=7080s) |
| 34 | Object storage and CDN | [1:58:00](https://www.youtube.com/watch?v=oz5c88cO5P8&t=7080s) |
| 35 | Rank at read time | [2:35:13](https://www.youtube.com/watch?v=oz5c88cO5P8&t=9313s) |
