# DIVI - Tech Stack

## Mobile App
- **Framework**: Flutter (Dart) for Android and iOS
- **State Management**: Riverpod / Bloc
- **Local Storage**: Drift (SQLite) or Isar for offline message caching
- **Realtime**: Socket.IO client

## Backend
- **Framework**: Node.js + NestJS
- **Realtime Engine**: Socket.IO (migrate to Centrifugo at scale)
- **Authentication**: JWT + Refresh Tokens
- **Background Jobs**: Bull (Redis-based queue)

## Database
- **Primary DB**: PostgreSQL (Users, Chats, Channels, Messages)
- **Cache/Presence**: Redis
- **Search**: Meilisearch (Self-hosted)

## Media Storage & Calling
- **Object Storage**: Cloudflare R2 (Free tier) or self-hosted MinIO
- **SFU (Calls)**: LiveKit (Self-hosted WebRTC)
- **TURN Server**: coturn (Self-hosted NAT traversal)

## Infrastructure
- **Server**: Oracle Cloud Always-Free VM (4 ARM CPU, 24GB RAM)
- **Deployment**: Docker Compose
