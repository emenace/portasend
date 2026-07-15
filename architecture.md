# Technical Architecture & System Specification - PortaSend

**Document Version:** 1.0.0  
**Target Platform:** Node.js (v18+) + Express + Socket.IO + SQLite  
**Architecture Style:** Event-Driven Client-Server Relay with Ephemeral Storage  

---

## 1. System Overview & High-Level Architecture

PortaSend is built on a hybrid REST and WebSocket architecture designed for real-time signaling and reliable file streaming across different internet connections.

```
       +-------------------------------------------------------------+
       |                        Client Layer                         |
       |  Vanilla HTML5/ES6 + Tailwind CSS (Green Emerald Theme)     |
       |  WebSocket Client (Socket.IO) + REST Fetch / FormData       |
       +-------------------------------------------------------------+
               | (Real-Time Signaling)            | (File Stream / REST API)
               v                                  v
       +-------------------------------------------------------------+
       |                        Server Layer                         |
       |  Node.js + Express HTTP Server                              |
       |  +-- Socket.IO Server (Rooms keyed by 5-digit Session ID)   |
       |  +-- Multer Multipart File Upload & Streaming Engine        |
       +-------------------------------------------------------------+
               | (Metadata & State)               | (Physical File Storage)
               v                                  v
       +-----------------------+          +--------------------------+
       |   Storage Layer       |          |      Disk Layer          |
       |  SQLite Database      |          |  /uploads/<UUID>.bin     |
       |  (better-sqlite3)     |          |  (Max 5-min retention)   |
       +-----------------------+          +--------------------------+
               ^                                  ^
               | (Purge Expired Records)          | (Unlink Expired Files)
       +-------------------------------------------------------------+
       |                   Background Worker Layer                   |
       |  Automated TTL Cleanup Engine (`setInterval` every 30s)     |
       |  WHERE expires_at <= NOW()                                  |
       +-------------------------------------------------------------+
```

---

## 2. Component Specifications

### 2.1 Frontend Architecture (Client)
- **Tech Stack**: Vanilla HTML5, modern ES6 Modules (`/public/js/*.js`), and **Tailwind CSS (`v3/v4` via CDN or minimal build)**.
- **State Management**:
  - `localStorage`: Stores `device_id` (persistent UUID), `display_name`, and preferred theme (`dark` / `light`).
  - `sessionState`: In-memory tracking of the current `session_id_5digit`, active peers in the session, and ongoing transfer queue.
- **Real-Time UI Engine**:
  - CSS animations (`animate-ping`) combined with dynamic DOM manipulation render connected peers inside the emerald concentric rings.

### 2.2 Backend Application (Node.js + Express + Socket.IO)
- **HTTP Server (`server.js`)**: Serves static assets from `/public` and hosts REST endpoints for file upload and download.
- **Signaling Server (`Socket.IO`)**: Manages room rooms (`room:${session_id_5digit}`). Handles real-time device discovery across different networks.
- **Multipart Handler (`multer`)**: Confirms incoming payload sizes (`max 10 files`, size verification) and writes directly to `/uploads/` with UUID names.

### 2.3 Background Cleanup Worker (`cleanupWorker.js`)
- Runs every **30 seconds** (`setInterval`).
- Queries the SQLite `files` table:
  ```sql
  SELECT file_id, stored_name FROM files WHERE expires_at <= CURRENT_TIMESTAMP;
  ```
- Executes `fs.unlink()` on matching files in `/uploads/`.
- Deletes expired database records from `files` and `transfers`, and emits a `file:expired` Socket.IO event to active clients in the corresponding session.

---

## 3. SQLite Database Schema (`portasend.sqlite`)

We utilize SQLite (`better-sqlite3` recommended for synchronous, zero-latency performance or `sqlite3`) with WAL (Write-Ahead Logging) enabled (`PRAGMA journal_mode = WAL;`).

### 3.1 `sessions` Table
Tracks active 5-digit session rooms across different internet locations.
```sql
CREATE TABLE IF NOT EXISTS sessions (
  session_id_5digit INTEGER PRIMARY KEY, -- Random 5-digit number (10000-99999)
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_active_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_sessions_expires ON sessions(expires_at);
```

### 3.2 `devices` Table
Tracks client devices currently connected to a 5-digit session.
```sql
CREATE TABLE IF NOT EXISTS devices (
  device_id TEXT PRIMARY KEY,            -- Client-generated UUID
  socket_id TEXT NOT NULL,               -- Current active Socket.IO connection ID
  display_name TEXT NOT NULL,            -- Friendly name (e.g., 'emenace', 'Emerald Lynx')
  device_type TEXT DEFAULT 'desktop',    -- 'desktop', 'mobile', 'tablet'
  session_id_5digit INTEGER NOT NULL,    -- Foreign Key -> sessions(session_id_5digit)
  last_active TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(session_id_5digit) REFERENCES sessions(session_id_5digit) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_devices_session ON devices(session_id_5digit);
```

### 3.3 `transfers` Table
Tracks transfer packages (up to 10 files per package).
```sql
CREATE TABLE IF NOT EXISTS transfers (
  transfer_id TEXT PRIMARY KEY,          -- UUID for the transfer batch
  session_id_5digit INTEGER NOT NULL,    -- 5-digit room ID
  sender_device_id TEXT NOT NULL,        -- Foreign Key -> devices(device_id)
  receiver_device_id TEXT NOT NULL,      -- Target device UUID
  total_files INTEGER NOT NULL,          -- Must be <= 10
  status TEXT DEFAULT 'pending',         -- 'pending', 'transferring', 'completed', 'expired'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,         -- created_at + 300 seconds (5 minutes)
  FOREIGN KEY(session_id_5digit) REFERENCES sessions(session_id_5digit) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_transfers_expires ON transfers(expires_at);
```

### 3.4 `files` Table
Stores individual file metadata associated with a transfer package.
```sql
CREATE TABLE IF NOT EXISTS files (
  file_id TEXT PRIMARY KEY,              -- Random UUID
  transfer_id TEXT NOT NULL,             -- Foreign Key -> transfers(transfer_id)
  session_id_5digit INTEGER NOT NULL,    -- Denormalized index for rapid worker lookup
  original_name TEXT NOT NULL,           -- Sanitized user filename (e.g., 'Report.pdf')
  stored_name TEXT NOT NULL,             -- UUID filename on disk (e.g., 'abc-123.bin')
  file_size BIGINT NOT NULL,             -- Size in bytes
  mime_type TEXT NOT NULL,               -- e.g., 'application/pdf'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,         -- created_at + 300 seconds
  FOREIGN KEY(transfer_id) REFERENCES transfers(transfer_id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_files_expires ON files(expires_at);
```

---

## 4. REST API & Socket.IO Signaling Catalog

### 4.1 REST API Endpoints

#### `POST /api/upload`
- **Headers**: `Content-Type: multipart/form-data`
- **Body (`FormData`)**:
  - `files[]`: Up to **max 10 files**.
  - `transfer_id`: Unique batch UUID.
  - `session_id_5digit`: Target 5-digit session ID.
  - `sender_device_id`: Sender's UUID.
  - `receiver_device_id`: Recipient's UUID.
- **Server Validation**: Rejects requests if `files.length > 10` with `400 Bad Request` (`Error: Maximum 10 files exceeded`).
- **Response**: `201 Created` with JSON summary of stored `file_id`s and `expires_at` timestamp.

#### `GET /api/download/:file_id`
- **Description**: Streams the requested file if `expires_at > CURRENT_TIMESTAMP`.
- **Headers Sent**: 
  - `Content-Disposition: attachment; filename="<original_name>"`
  - `Content-Type: <mime_type>`
- **Error Behavior**: Returns `404/410 Gone` if the file has expired or been cleaned up.

#### `GET /api/session/:session_id_5digit`
- **Description**: Validates whether a 5-digit session exists and returns the count of active devices.

---

### 4.2 Socket.IO Event Catalog

| Event Name | Direction | Payload Example | Description |
| :--- | :--- | :--- | :--- |
| `session:join_5digit` | Client -> Server | `{ session_id_5digit: 83921, device: {...} }` | Client joins room `83921`. Server registers device in SQLite and notifies room. |
| `session:leave` | Client -> Server | `{ session_id_5digit: 83921, device_id: '...' }` | Client gracefully leaves room or closes browser tab. |
| `device:list` | Server -> Client | `[{ device_id, display_name, device_type }]` | Sent upon joining; contains all currently connected peers in the 5-digit room. |
| `device:update` | Server -> Client | `{ action: 'joined'|'left'|'renamed', device: {...} }` | Broadcasted to room when a peer joins, disconnects, or edits their display name. |
| `transfer:init` | Server -> Client | `{ transfer_id, sender_name, files: [...], expires_at }` | Sent to target `receiver_device_id` notifying them of incoming files and starting the 5-minute countdown. |
| `transfer:progress` | Client -> Server -> Client | `{ transfer_id, progress_percent, speed, eta }` | Real-time byte upload/download progress updates relayed to recipient. |
| `transfer:complete` | Server -> Client | `{ transfer_id, download_ready: true }` | Notifies recipient that all chunks are written and download links are live. |
| `file:expired` | Server -> Client | `{ transfer_id, file_ids: [...] }` | Emitted by `cleanupWorker` when the 5-minute TTL expires, triggering UI card gray-out. |

---

## 5. Security & Privacy Guardrails

1. **Path Sanitization**: All disk reads and writes use strict path resolution:
   ```javascript
   const safePath = path.resolve(UPLOAD_DIR, path.basename(file.stored_name));
   if (!safePath.startsWith(UPLOAD_DIR)) throw new Error('Path Traversal Attack Detected');
   ```
2. **Prepared Statements**: All SQLite queries must use parameterized bindings (`?` or named parameters `@id`) to eliminate SQL injection vulnerabilities completely.
3. **5-Minute Privacy Guarantee**: The background cleanup worker (`cleanupWorker.js`) must be robust against crash loops using `try/catch` wrappers to ensure physical files are never left behind beyond their 300-second window.
