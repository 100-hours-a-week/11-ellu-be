# Looper: AI-Powered Team Calendar (Backend)

Looper turns meeting notes and recordings into scheduled tasks on a shared, real-time team calendar.

<!-- 
<img width="2526" height="834" alt="image" src="https://github.com/user-attachments/assets/d0f28c87-41a5-4a0a-992e-547fce1615be" /> -->

**Why we built it:** After a meeting, someone still has to turn the notes into tasks, set dates, and update everyone's calendar by hand. Looper automates that step, using each project's own wiki as context so that the generated tasks fit the project.

## Results

| Improvement | Result |
| --- | --- |
| Project lookup latency (p95) | **32.3% lower** with Redis caching |
| Redis cache hit rate | **96%** |
| Key database queries | Moved from sequential scans to index scans; N+1 queries removed |

<!-- TODO: add how you measured these (tool, number of users or requests, dataset size) and the before/after values in ms. -->

## Features

- **Meeting notes to tasks:** Upload a transcript or audio file, and AI generates key tasks and a detailed schedule based on the project's wiki.
- **Real-time shared calendar:** Schedule changes appear immediately for all connected team members.
- **Personal planning chatbot:** Helps users plan workouts, study sessions, and work tasks, with responses streamed token by token.
- **Live notifications:** Delivered to the client as they happen.

## Architecture

Clients connect through a load balancer to the Spring Boot backend pods. AI work runs in a separate FastAPI server.
<img width="2778" height="1020" alt="image" src="https://github.com/user-attachments/assets/1d50af8b-1fef-4e11-a5d8-671e93e7acff" />


## Tech Stack

| Technology | Used for |
| --- | --- |
| Spring Boot, JPA | Backend application and data access |
| PostgreSQL | Primary database |
| Kafka | Asynchronous processing and chatbot response streams |
| Redis | Caching, session data, and broadcasting SSE/WebSocket events across pods |
| WebSocket | Two-way updates for the shared calendar |
| Server-Sent Events (SSE) | One-way streaming for chat and notifications |
| FastAPI | AI server for chat and task extraction |

## Engineering Decisions

### Delivering real-time events across multiple pods

**Problem:** With several backend pods, the pod that handles an event may not hold the connection of the user who needs it.

**Solution:** Events are broadcast between pods through Redis, so each pod can forward them to its own connected clients.

### Choosing a cache strategy for each type of data

| Data | Access pattern | Strategy |
| --- | --- | --- |
| Project information | Read often, rarely changed | Cache-aside with a long TTL |
| Notifications | Added often, never edited or deleted | Write-through with a TTL |

Two safeguards protect the database when cached data expires:

- **Cache avalanche:** Random jitter on TTLs keeps many keys from expiring at the same time.
- **Cache stampede:** A distributed lock keeps many requests from rebuilding the same expired key at once.

### Reducing database query time

**Problem:** Some queries scanned full tables, and JPA relationships caused N+1 queries.

**Solution:** Added indexes that match the query conditions, which replaced sequential scans with index scans and reduced the rows filtered after reading. Fixed the N+1 queries to cut the number of database round trips.

e.g. Schedule lookup: 120 ms to 8 ms (EXPLAIN ANALYZE, 100K rows)

## My Role
I was the primary backend engineer on a cross-functional team of 7, working with 3 AI engineers, 2 cloud infrastructure engineers, and 1 web frontend engineer.
