# AI Agent Operating Instructions & Guidelines - PortaSend

**Document Purpose:** This document serves as the authoritative operational guide, coding standard, and architectural guardrail for AI agents, automated assistants, or human developers contributing to the **PortaSend** codebase.

---

## 1. Core Project Philosophy & Vision

1. **Simplicity Over Complexity**: PortaSend is an ephemeral cloud session file relay. It must remain lightweight, snappy, and login-free.
2. **Visual Excellence (Green Emerald Theme)**: The UI must feel state-of-the-art and visually stunning at first glance. Use curated **Green Emerald (`#10b981`, `#059669`) accents**, smooth radar concentric ring micro-animations, glassmorphism, and responsive design. Do not produce generic or plain layouts.
3. **Strict Ephemeral Privacy**: Files exist only for **5 minutes (300 seconds)**. Never bypass, extend, or disable the automated cleanup engine during production runs.
4. **Cross-Network Device Linking via 5-Digit Session ID**: Devices discover each other across different internet locations using a random integer between `10000` and `99999`. Always treat `session_id_5digit` as an integer.

---

## 2. Technology Constraints & Guardrails

When generating or modifying code for PortaSend, you **MUST STRICTLY OBSERVE** the following stack constraints:

| Layer | Allowed / Required Technology | Forbidden / Prohibited |
| :--- | :--- | :--- |
| **Frontend Structure** | Vanilla HTML5, semantic tags, modern ES6 Modules (`/public/js/*.js`) | SPA frameworks (React, Vue, Next.js, Angular, Svelte) unless explicitly ordered by USER |
| **Frontend Styling** | **Tailwind CSS** (via CDN or minimal CLI tool), custom CSS variables (`index.css`) | Heavy UI component libraries (Bootstrap, Material UI, Bulma) |
| **Backend Runtime** | Node.js (v18+) with Express HTTP framework | Deno, Bun, Python/Django, PHP, Ruby |
| **Real-Time Signaling** | **Socket.IO** (`socket.io` server + `socket.io-client`) | Raw `ws` library without fallback/room abstractions |
| **Database & Storage** | **SQLite** (`better-sqlite3` or `sqlite3`) with local disk storage (`/uploads/`) | MySQL, PostgreSQL, MongoDB, Redis, AWS S3 / Cloud storage APIs |

---

## 3. Strict Functional Rules for Code Generation

### 3.1 File Limit Enforcement (`Max 10 Files`)
Whenever building or updating the upload handling engine:
- **Client-Side Validation**: Before initiating a transfer or API request, verify `files.length <= 10`. If exceeded, block the request and show a user-friendly emerald/red toast notification.
- **Server-Side Validation (`multer` + Express)**: Configure `multer` with `limits: { files: 10 }`. If a payload exceeds 10 files, catch the `MulterError` (`LIMIT_FILE_COUNT`) and return `400 Bad Request` with a clean JSON error.

### 3.2 5-Digit Session ID Handling (`10000` to `99999`)
- When generating a new session ID, always use:
  ```javascript
  const generateSessionId = () => Math.floor(10000 + Math.random() * 90000);
  ```
- Validate incoming session IDs on Socket.IO joins and API requests using regex `^[0-9]{5}$` or integer bounds checks (`id >= 10000 && id <= 99999`).

### 3.3 5-Minute Time-To-Live (TTL) & Cleanup Worker
- When inserting into `transfers` and `files`, set `expires_at` exactly to `CURRENT_TIMESTAMP + 300 seconds` (or `Date.now() + 300 * 1000`).
- Ensure `cleanupWorker.js` runs continuously in the background (`setInterval(cleanExpiredFiles, 30 * 1000)`).
- When deleting physical files from `/uploads/`, always use `fs.unlink()` wrapped in `try/catch` (or `fs.promises.unlink().catch(...)`) so missing files do not crash the Node.js process.

---

## 4. Security & Privacy Guardrails

1. **Prevent SQL Injection**:
   - **RULE**: NEVER concatenate strings into SQL queries.
   - **CORRECT (`better-sqlite3`)**:
     ```javascript
     const stmt = db.prepare('SELECT * FROM files WHERE transfer_id = ?');
     const files = stmt.all(transferId);
     ```
2. **Prevent Directory Traversal & Disk Exposure**:
   - **RULE**: Never store files on disk using user-supplied names.
   - **CORRECT**: Use `crypto.randomUUID()` for the physical disk filename (`/uploads/e4b1-89c2...bin`). Store the original filename solely in the `files.original_name` SQLite column.
   - When serving downloads in `GET /api/download/:file_id`, resolve paths safely:
     ```javascript
     const filePath = path.resolve(UPLOAD_DIR, path.basename(fileRecord.stored_name));
     if (!filePath.startsWith(UPLOAD_DIR)) {
       return res.status(403).json({ error: 'Forbidden' });
     }
     ```

---

## 5. UI/UX Quality & Micro-Animation Standards

When creating or refining frontend code (`index.html`, `main.js`, `index.css`):
- **Radar Concentric Rings**: Ensure smooth rings expand outwards from the center node using Tailwind's `animate-ping` combined with subtle border opacities (`border-emerald-500/20`, `border-emerald-500/10`).
- **Live Countdown Synchronization**: When rendering received files, calculate remaining seconds (`Math.max(0, Math.floor((expiresAt - Date.now()) / 1000))`) and format neatly (`mm:ss`). Update every second using `setInterval` or `requestAnimationFrame`.
- **Responsive Touch Design**: Drag-and-drop works well on desktop, but on mobile/tablets (`pointer-events`), ensure clicking/tapping a remote device avatar opens the file browser smoothly (`<input type="file" multiple class="hidden">`).

---

## 6. Verification Checklist Before Marking Tasks Complete

Before completing any task or stage in `development_stage.md`, verify:
- [ ] No unhandled Promise rejections or Node.js crashes on error paths.
- [ ] Prepared SQL statements used 100% of the time.
- [ ] Max 10 files check validated both on frontend and backend.
- [ ] 5-digit integer Session ID correctly links devices across different browser tabs/contexts.
- [ ] Expired files cleanly unlinked from `/uploads/` and removed from `files`/`transfers` tables after 300 seconds.
- [ ] UI maintains visual fidelity with Green Emerald accents (`#10b981`) across both desktop and mobile viewports.
