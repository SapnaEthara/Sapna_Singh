# NexaPlay: Project Instruction Document

---

## Purpose of This Document

This document defines the complete requirements, behaviour, and expected deliverables for NexaPlay — a browser-based multiplayer online gaming platform. It is written for the development team and serves as the single source of truth for everything that must be built. Every screen, feature, system, and output described here must be implemented exactly as specified. Nothing in this document is optional unless explicitly stated.

---

## Table of Contents

1. [Project Summary](#1-project-summary)
2. [Technology Stack](#2-technology-stack)
3. [Application Architecture](#3-application-architecture)
4. [Core Features](#4-core-features)
5. [Game & Session Management](#5-game--session-management)
6. [User Roles & Permissions](#6-user-roles--permissions)
7. [UI / UX Screen Specifications](#7-ui--ux-screen-specifications)
8. [API & Integration Requirements](#8-api--integration-requirements)
9. [Security & Compliance](#9-security--compliance)
10. [Performance Requirements](#10-performance-requirements)
11. [Build & Deployment Requirements](#11-build--deployment-requirements)
12. [Deliverables Checklist](#12-deliverables-checklist)

---

## 1. Project Summary

NexaPlay is a browser-based multiplayer online gaming platform. Players can browse a catalogue of casual and competitive games, join live game sessions, compete in real time against other players, and track their performance through a personal stats dashboard. The platform supports real-time multiplayer gameplay, in-game chat, leaderboards, and a matchmaking system.

The platform targets two primary user groups: casual players who want to jump into a quick game without any installation, and competitive players who want ranked matches, tournament brackets, and detailed performance analytics. All gameplay runs inside the browser with no software download required.

---

## 2. Technology Stack

### 2.1 Frontend

| Layer | Technology | Purpose |
|---|---|---|
| Framework | React 18 (TypeScript) | Component-based UI and state management |
| Styling | Tailwind CSS | Utility-first responsive design |
| Real-Time Communication | WebSocket (Socket.IO client) | Live game state sync and in-game chat |
| Game Rendering | Phaser 3 | 2D browser game engine for casual titles |
| State Management | Zustand | Global state for sessions, matchmaking, and user |
| Routing | React Router v6 | Client-side navigation |
| Build Tool | Vite | Fast HMR development and optimised production builds |

### 2.2 Backend

| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js 20 LTS | Server-side JavaScript runtime |
| Framework | Express.js | REST API routing and middleware |
| WebSocket Server | Socket.IO | Real-time game events, matchmaking, and chat |
| Database | PostgreSQL 16 | User accounts, game records, leaderboard data |
| ORM | Prisma | Type-safe database queries and migrations |
| Authentication | JWT + OAuth2 (Google) | Secure session tokens and social login |
| Cache | Redis 7 | Active session state, matchmaking queues, leaderboard caching |
| File Storage | AWS S3 | User avatars and game asset bundles |

### 2.3 Infrastructure

| Component | Service | Notes |
|---|---|---|
| Hosting | AWS EC2 (t3.medium) | Backend API and Socket.IO game server |
| CDN / Frontend | AWS CloudFront + S3 | Static React build and game assets served globally |
| CI/CD | GitHub Actions | Automated test, build, and deploy pipeline |
| Monitoring | Datadog | Error tracking, latency metrics, uptime alerts |
| SSL | AWS Certificate Manager | HTTPS on all endpoints |

---

## 3. Application Architecture

### 3.1 Module Overview

| Module | Responsibility |
|---|---|
| AuthModule | Registration, login, JWT issuance, OAuth2 callback handling |
| UserModule | Profile management, avatar upload, stats and preferences |
| GameCatalogueModule | Browse, search, and filter available games |
| MatchmakingModule | Skill-based queue management and room assignment |
| GameSessionModule | Create, join, and close live game sessions; sync game state |
| LeaderboardModule | Global and per-game rankings, weekly reset logic |
| ChatModule | In-game text chat and lobby chat with profanity filtering |
| TournamentModule | Bracket creation, match scheduling, result recording |
| NotificationModule | Email and in-app alerts for match invites, results, and system events |

### 3.2 Data Flow — Real-Time Game Session

The following sequence describes the data flow during an active multiplayer game session:

1. A player clicks Join Match. The MatchmakingModule checks the Redis queue for an opponent at a similar skill level.
2. When two players are matched, the server creates a GameSession record in PostgreSQL and emits a `match:found` event to both clients.
3. Both clients connect to the assigned Socket.IO game room.
4. Player inputs are sent to the server as Socket.IO events on every action.
5. The server validates each input, updates the in-memory game state, and broadcasts the updated state to all players in the room.
6. On game end, the final state is persisted to PostgreSQL, leaderboard scores are updated in Redis, and a `game:ended` event is emitted to all participants.
7. Post-game stats are available immediately on the results screen.

---

## 4. Core Features

### 4.1 Matchmaking System

The matchmaking system pairs players for competitive game modes. The following rules apply without exception:

- A player enters the matchmaking queue by clicking Find Match on any ranked game page.
- The system must find an opponent within 30 seconds. If no match is found in 30 seconds, the skill window widens by 10% every 15 seconds until a match is found or the player cancels.
- Two players may not be matched against each other more than once in the same 60-minute window.
- The matchmaking queue must display a live timer showing how long the player has been searching.
- Players already in an active game session cannot enter another matchmaking queue.

### 4.2 Real-Time Game State Synchronisation

All multiplayer games on NexaPlay share a common synchronisation protocol. The following requirements apply to every game title on the platform:

- Game state updates must be broadcast to all players in a room within 50 ms of the triggering action under normal network conditions.
- Each game frame is identified by a monotonically increasing frame counter. The server is the authority for all frame counters. Client-side predictions are displayed locally but overridden immediately on server confirmation.
- If a player's connection drops mid-game, the server must hold their game state for up to 60 seconds to allow reconnection. After 60 seconds, the player forfeits the match.
- All player inputs must be validated server-side before the game state is updated. Clients that send invalid inputs three times in one session are disconnected automatically.

### 4.3 In-Game Chat

Every live game session includes a chat panel. The following rules apply:

- Chat messages must appear for all players in the room within 200 ms of being sent.
- A profanity filter runs on every message before it is broadcast. Messages containing banned words are blocked and the sender receives a warning.
- A player who triggers the profanity filter three times in one game session is muted for the remainder of that session.
- Chat history is not persisted after the game session ends.
- Players may mute any other player individually. Muting takes effect immediately and persists for 24 hours across sessions.

### 4.4 Leaderboard

The leaderboard tracks player rankings for each game title and globally across all games:

- Rankings are updated within 5 seconds of a game session ending.
- A global leaderboard shows the top 100 players ranked by total points across all games.
- A per-game leaderboard shows the top 100 players for each individual game title.
- Weekly leaderboards reset every Monday at 00:00 UTC. The top 3 players on each weekly leaderboard receive a badge added to their profile.
- A player's own rank must be visible at the bottom of the leaderboard table even when they are not in the top 100.

---

## 5. Game & Session Management

### 5.1 Game Modes

| Mode | Description | Max Players | Session Duration |
|---|---|---|---|
| Casual | Unranked match, no effect on leaderboard | 2 to 4 | No time limit |
| Ranked | Skill-based match, updates leaderboard score | 2 | No time limit |
| Tournament | Bracket match within a scheduled tournament | 2 | Defined per tournament |
| Solo Practice | Single-player against AI opponent | 1 | No time limit |

### 5.2 Session Lifecycle

- **Queuing:** Player has entered matchmaking and is waiting for an opponent.
- **Lobby:** Match is found. Both players are in the pre-game lobby confirming readiness.
- **Active:** Game is in progress. Real-time sync is live.
- **Paused:** Host has paused a casual session. Ranked sessions cannot be paused.
- **Ended:** Game is complete. Results are recorded. Session data is persisted.

A lobby session where one player does not confirm readiness within 60 seconds is cancelled automatically. The player who did not confirm is returned to the matchmaking queue with a 2-minute penalty timer before they can queue again.

### 5.3 Supported Game Titles at Launch

| # | Title | Genre | Max Players |
|---|---|---|---|
| 1 | HexBlitz | Puzzle | 2 |
| 2 | SpeedArena | Racing | 4 |
| 3 | CardDuel | Card Strategy | 2 |
| 4 | BlockRush | Arcade | 2 |
| 5 | GridWars | Turn-based Strategy | 2 |

Additional game titles may be added post-launch by uploading a new game bundle through the Admin panel. Game titles are stored in the database and must not be hard-coded in any frontend or backend file.

---

## 6. User Roles & Permissions

| Permission | Guest | Player | Moderator | Admin |
|---|---|---|---|---|
| Browse game catalogue | Yes | Yes | Yes | Yes |
| Play casual games | No | Yes | Yes | Yes |
| Play ranked games | No | Yes | Yes | Yes |
| Enter tournaments | No | Yes | Yes | Yes |
| View leaderboard | Yes | Yes | Yes | Yes |
| Mute other players | No | Yes | Yes | Yes |
| Access chat | No | Yes | Yes | Yes |
| Remove chat messages | No | No | Yes | Yes |
| Ban players | No | No | Yes | Yes |
| Create tournaments | No | No | No | Yes |
| Add game titles | No | No | No | Yes |
| Manage user accounts | No | No | No | Yes |

---

## 7. UI / UX Screen Specifications

### 7.1 Landing Page

The landing page is the first page an unauthenticated visitor sees. It must contain exactly the following elements:

- Hero section with the NexaPlay name, tagline ("Play More. Win More."), and a prominent Call-to-Action button labelled "Play Now Free".
- A feature highlights row showing three cards: Instant Matchmaking, Browser-Based Gameplay, and Live Leaderboards.
- A live activity ticker below the feature row showing the current number of active players and games in progress, updated every 10 seconds.
- A game preview carousel showing the five launch titles with a thumbnail, genre tag, and a Play button for each.
- A footer containing links to About, Terms of Service, Privacy Policy, and a contact email address.

### 7.2 Game Catalogue Page

The catalogue page lists all available game titles. It must include:

- A search bar that filters games by title in real time as the user types. Results must update within 100 ms of each keystroke.
- A genre filter panel on the left side with one checkbox per genre. Multiple genres may be selected simultaneously.
- A sort control with options for Most Played, Highest Rated, and Newest.
- Each game card shows the title, genre tag, active player count, average rating out of 5, and a Play button.
- Clicking Play on a game card navigates directly to the game lobby for that title.

### 7.3 Player Dashboard

The dashboard is the first screen shown after login. It must include:

- A stats summary panel showing total games played, total wins, win rate percentage, and current global rank.
- An active tournaments panel listing any tournaments the player is currently enrolled in, with the next scheduled match time.
- A recent games list showing the last 10 completed games with the game title, result (win or loss), and points gained or lost.
- A quick-play section showing the three most recently played games with a single-click Play Again button.
- A notification bell in the header showing unread count and a dropdown listing recent match invites and system alerts.

### 7.4 Game Room

The Game Room is the active gameplay interface. The layout must follow these specifications exactly:

| Panel | Position | Content |
|---|---|---|
| Game Canvas | Centre of screen, 70% width | Phaser 3 rendered game, full interaction area |
| Player Info Bar | Top of screen, full width | Player names, scores, and current match timer |
| Chat Panel | Right side, 30% width | Live chat with message input at the bottom |
| Control Bar | Fixed bottom of screen | Pause (casual only), forfeit, mute toggle, settings |

The Game Room must be fully responsive down to a minimum viewport width of 768 px. On viewports below 768 px, the chat panel collapses into a toggle drawer accessible via a chat icon button.

### 7.5 Results Screen

After every game session ends, a results screen is shown before the player returns to the dashboard. The results screen must contain:

- Match outcome banner stating Win or Loss in large text.
- Points gained or lost, and the player's updated global rank.
- A side-by-side comparison of both players' stats for the completed match.
- A Rematch button that sends a rematch request to the opponent. The opponent has 30 seconds to accept before the request expires.
- A Return to Lobby button that navigates back to the game catalogue.

---

## 8. API & Integration Requirements

### 8.1 REST API Endpoints

All API endpoints must follow REST conventions and return JSON. Authentication is required on all endpoints except `/auth/login`, `/auth/register`, and `/auth/oauth/google`.

| Method | Endpoint | Description |
|---|---|---|
| POST | /auth/register | Create a new player account |
| POST | /auth/login | Authenticate and receive JWT |
| GET | /auth/oauth/google | Initiate Google OAuth2 flow |
| GET | /users/:id | Get player profile and stats |
| PATCH | /users/:id | Update player profile or avatar |
| GET | /games | List all available game titles |
| GET | /games/:id | Get game details and active session count |
| POST | /sessions | Create a new casual game session |
| GET | /sessions/:id | Get session details and current state |
| POST | /sessions/:id/join | Join an existing session |
| POST | /sessions/:id/end | End a session and record results |
| GET | /leaderboard | Get global leaderboard top 100 |
| GET | /leaderboard/:gameId | Get per-game leaderboard top 100 |
| GET | /tournaments | List all active and upcoming tournaments |
| POST | /tournaments | Create a new tournament (Admin only) |
| POST | /tournaments/:id/join | Enroll a player in a tournament |

### 8.2 WebSocket Events

| Event Name | Direction | Payload |
|---|---|---|
| match:found | Server to Client | `{ sessionId, opponentId, opponentName, gameId }` |
| match:cancelled | Server to Client | `{ reason }` |
| game:state | Server to Client | `{ frameId, state }` |
| game:input | Client to Server | `{ frameId, action, payload }` |
| game:ended | Server to Client | `{ winnerId, finalState, pointsChange }` |
| chat:message | Client to Server | `{ senderId, text, timestamp }` |
| chat:broadcast | Server to Client | `{ senderId, senderName, text, timestamp }` |
| player:disconnected | Server to Client | `{ userId, holdDurationSeconds }` |
| player:reconnected | Server to Client | `{ userId }` |

---

## 9. Security & Compliance

### 9.1 Authentication & Authorisation

- All API routes except public auth endpoints must require a valid JWT in the Authorization header.
- JWTs must expire after 24 hours. Refresh tokens must expire after 30 days.
- Role-based access control must be enforced server-side on every protected endpoint. Frontend role checks alone are not sufficient.
- OAuth2 state parameter must be validated on callback to prevent CSRF.

### 9.2 Anti-Cheat

- All player inputs are validated server-side before being applied to the game state. No client-reported game outcomes are accepted.
- Input rate limiting is applied per player per session. A player sending more than 60 input events per second is disconnected immediately.
- Game results are computed only by the server. Any client attempt to submit a result directly to the results endpoint without a valid server-issued session token returns a 403 error.

### 9.3 Data Privacy

- Players may request deletion of all their data at any time via the Account Settings page. Deletion must complete within 72 hours and include all associated records in PostgreSQL and files in S3.
- The platform must comply with GDPR for players in the European Union.

### 9.4 Transport Security

- All communication between client and server must use HTTPS. HTTP requests must redirect to HTTPS.
- WebSocket connections must use WSS (WebSocket Secure) exclusively.

---

## 10. Performance Requirements

| Metric | Target | Measurement Condition |
|---|---|---|
| Matchmaking wait time | Less than 30 s | Average across all ranked queues during peak hours |
| Game state broadcast latency | Less than 50 ms | From server processing to client receipt under 50 Mbps connection |
| Chat message delivery | Less than 200 ms | From send to display for all players in the room |
| Leaderboard update delay | Less than 5 s | From game end event to leaderboard reflecting new score |
| Page load time | Less than 2 s | First Contentful Paint on a 4G connection |
| Concurrent players supported | 5,000 | Without degradation to latency targets |
| Uptime SLA | 99.5% | Measured monthly, excluding scheduled maintenance windows |

---

## 11. Build & Deployment Requirements

### 11.1 Environment Configuration

All environment-specific values must be stored in environment variables. No API keys, database credentials, or service URLs may be hard-coded in any source file.

| Variable | Used In | Description |
|---|---|---|
| DATABASE_URL | Backend | PostgreSQL connection string |
| REDIS_URL | Backend | Redis connection string |
| JWT_SECRET | Backend | Secret key for JWT signing |
| GOOGLE_OAUTH_CLIENT_ID | Backend | Google OAuth2 client ID |
| GOOGLE_OAUTH_CLIENT_SECRET | Backend | Google OAuth2 client secret |
| AWS_ACCESS_KEY_ID | Backend | AWS credentials for S3 |
| AWS_SECRET_ACCESS_KEY | Backend | AWS credentials for S3 |
| S3_BUCKET_NAME | Backend | Target S3 bucket for avatars and game assets |
| VITE_API_BASE_URL | Frontend | Base URL for backend REST API |
| VITE_SOCKET_URL | Frontend | WebSocket server URL |

### 11.2 CI/CD Pipeline

The GitHub Actions pipeline must execute the following steps in order on every push to main:

1. Run all unit and integration tests. Fail the pipeline if any test fails.
2. Run ESLint on frontend and backend. Fail the pipeline if any error-level lint rule is violated.
3. Build the React frontend with Vite. Fail if the build produces any TypeScript errors.
4. Run Prisma migrate deploy against the staging database.
5. Deploy the backend to the staging EC2 instance via SSH.
6. Upload the frontend build to the staging S3 bucket and invalidate the CloudFront cache.
7. Run smoke tests against the staging environment. Fail if any critical path test fails.
8. On manual approval only, repeat steps 4 to 7 targeting the production environment.

### 11.3 Pre-Deployment Checklist

No deployment to production may proceed if any of the following items are unresolved:

- All environment variables are set correctly in the production environment.
- Database migrations have been reviewed and tested against a production-sized dataset.
- WebSocket game state sync has been tested with 100 simultaneous game sessions.
- Matchmaking queue logic has been verified for both peak and off-peak player counts.
- Profanity filter word list has been reviewed and approved before go-live.
- GDPR data deletion endpoint has been tested end-to-end.
- Load test has been run confirming 5,000 concurrent players meet all latency targets.
- SSL certificates are valid and auto-renewal is configured.

---

## 12. Deliverables Checklist

The following table lists every item that must be delivered. All 20 items are required. No deliverable may be omitted or partially completed.

| ID | Deliverable | Type | Notes |
|---|---|---|---|
| D-01 | Landing page with hero, feature highlights, activity ticker, game carousel, and footer | Frontend | Fully responsive; matches Section 7.1 |
| D-02 | User registration and login with email/password and Google OAuth2 | Auth | JWT issued on success; OAuth2 state validated |
| D-03 | Authenticated player dashboard with stats, tournaments, recent games, and quick-play | Frontend | Live data from REST API; no mock data in production |
| D-04 | Game catalogue page with search, genre filter, and sort controls | Frontend | Search results update within 100 ms of keystroke |
| D-05 | Game lobby screen with player readiness confirmation and 60-second timeout | Frontend + Backend | Cancels session and issues penalty timer on timeout |
| D-06 | Game Room with Phaser 3 canvas, player info bar, chat panel, and control bar | Frontend | Layout as specified in Section 7.4; responsive to 768 px |
| D-07 | Skill-based matchmaking queue with live wait timer and widening skill window | Feature | Match found within 30 s under normal load |
| D-08 | Real-time game state synchronisation via Socket.IO | Feature | Server authority; 50 ms broadcast latency; 60 s reconnect hold |
| D-09 | In-game chat with profanity filter, mute controls, and 200 ms delivery target | Feature | Mute persists 24 hours; chat not stored after session ends |
| D-10 | Global and per-game leaderboards with weekly reset and badge awards | Feature | Updated within 5 s of game end; weekly reset at 00:00 UTC Monday |
| D-11 | Results screen with outcome banner, stats comparison, and rematch request | Frontend | Rematch request expires after 30 s |
| D-12 | Tournament module with bracket creation, match scheduling, and result recording | Feature + Backend | Admin creates tournaments; players enroll via API |
| D-13 | Player profile page with stats, avatar upload, recent game history, and data deletion | Frontend + Backend | Data deletion request actionable from this page |
| D-14 | Admin panel for user management, game title management, and tournament creation | Frontend + Backend | Admin role only; accessible at /admin |
| D-15 | Moderator tools for chat message removal and player banning | Frontend + Backend | Moderator role; action logged with timestamp and moderator ID |
| D-16 | Full REST API with all endpoints defined in Section 8.1 | Backend | JWT auth on all protected routes; OpenAPI spec included |
| D-17 | WebSocket server implementing all events defined in Section 8.2 | Backend | Socket.IO; WSS in production |
| D-18 | Anti-cheat layer with server-side input validation and rate limiting | Backend | Players sending more than 60 inputs per second are disconnected |
| D-19 | GitHub Actions CI/CD pipeline for staging and production | DevOps | All steps as defined in Section 11.2; manual approval gate for production |
| D-20 | Load test report confirming 5,000 concurrent players meet all performance targets | QA | Submitted alongside production deployment |
