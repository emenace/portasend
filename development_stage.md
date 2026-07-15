# Day-by-Day Phased Development Roadmap (`development_stage.md`) - PortaSend

**Document Purpose:** This roadmap splits the implementation of **PortaSend** into 7 structured, manageable daily stages. Each day focuses on a distinct architectural layer or feature set, complete with clear objectives, required files, and verification checklists so you can make steady, measurable progress day by day.

---

## Stage 1 (Day 1) - Project Setup & Core Backend Foundation

### 🎯 Daily Objective
Initialize the Node.js project, install core dependencies (`express`, `socket.io`, `better-sqlite3`, `multer`), and establish the basic HTTP server and SQLite database connection.

### 📦 Deliverables & Files to Create
- `package.json` & `.env` (configuration and port settings, e.g., `PORT=3000`).
- `server.js` (Express application entry point and Socket.IO initialization).
- `src/db/database.js` (SQLite connection manager and schema auto-migration scripts for `sessions`, `devices`, `transfers`, and `files` tables).
- `public/index.html` (barebones skeleton to test server running).

### 🛠️ Step-by-Step Execution
1. Run `npm init -y` and install required packages:
   ```bash
   npm install express socket.io better-sqlite3 multer cors dotenv
   npm install -D nodemon
   ```
2. Create `src/db/database.js` executing `CREATE TABLE IF NOT EXISTS` queries from `architecture.md`.
3. Set up `server.js` with `http.createServer(app)` and bind Socket.IO (`new Server(httpServer)`).
4. Create a health-check endpoint `GET /api/health` returning `{ status: "ok", db: "connected" }`.

### ✅ Day 1 Verification Checklist
- [ ] Running `npm run dev` starts the server cleanly on port `3000` without errors.
- [ ] Inspecting `/Users/emenace/Documents/Apps /portasend/data/portasend.sqlite` confirms all 4 tables (`sessions`, `devices`, `transfers`, `files`) exist with WAL journal mode enabled.
- [ ] Visiting `http://localhost:3000/api/health` returns status OK.

---

## Stage 2 (Day 2) - Green Emerald Radar UI & Design System

### 🎯 Daily Objective
Build the responsive frontend layout using **Tailwind CSS** (`v3/v4`), crafting the concentric radar ripple circles, top navigation header, and local device badge with our Green Emerald (`#10b981`) aesthetic.

### 📦 Deliverables & Files to Create
- `public/index.html` (Full semantic HTML structure incorporating top navbar, center radar anchor, and side drawers).
- `public/css/index.css` (Tailwind directives and custom keyframe animations for smooth pulsing radar rings).
- `public/js/main.js` (Client-side identity initializer: checks `localStorage` for `device_id` and friendly display name).

### 🛠️ Step-by-Step Execution
1. Configure Tailwind CSS in `public/index.html` or build step, setting emerald primary palette (`emerald-500`, `emerald-600`) and slate dark glassmorphic background (`bg-slate-900 text-slate-100`).
2. Build the top header with 6 key icons (`👥 Sessions`, `🔗 Pairing`, `📲 PWA`, `🔔 History`, `⚙️ Settings`, `ℹ️ About`).
3. Implement the concentric radar circles centered at the bottom or middle of the screen using `animate-ping` and nested circular divs with partial borders (`border-emerald-500/20`).
4. Build the center local node badge (`Anda dikenal sebagai: [display_name] ✏️`) and allow clicking the pencil icon to edit the friendly name in `localStorage`.

### ✅ Day 2 Verification Checklist
- [ ] Opening `http://localhost:3000` displays a beautiful, modern emerald glassmorphic UI.
- [ ] Concentric circles pulse smoothly without causing horizontal/vertical layout scroll bars.
- [ ] Editing the local display name updates immediately on screen and persists across page reloads via `localStorage`.

---

## Stage 3 (Day 3) - 5-Digit Session Discovery & Real-Time Presence

### 🎯 Daily Objective
Connect the frontend WebSocket client (`Socket.IO`) to the backend and implement the **5-Digit Session ID** linking engine (`10000` to `99999`) across different internet connections.

### 📦 Deliverables & Files to Modify/Create
- `src/socket/signaling.js` (Backend Socket.IO event handler for `session:join_5digit`, `session:leave`, and `device:update`).
- `public/js/socketClient.js` (Frontend Socket.IO wrapper managing connection events and presence updates).
- `public/js/radarController.js` (Dynamically renders discovered remote peers as floating emerald nodes inside the radar rings).

### 🛠️ Step-by-Step Execution
1. Implement the **Sessions Modal** triggered by clicking the `👥` top icon: allows generating a random 5-digit number or entering an existing 5-digit session ID.
2. When joining `session_id_5digit` (e.g., `83921`), emit `session:join_5digit`. Backend registers the device in SQLite `devices` table linked to `83921` and joins `socket.join('room:83921')`.
3. Backend broadcasts `device:update` to all clients in `room:83921`.
4. Frontend `radarController.js` receives `device:list` and `device:update`, creating interactive floating circular nodes (`remote peer avatars`) for each connected device around the concentric circles.

### ✅ Day 3 Verification Checklist
- [ ] Open Browser Tab 1 (Desktop) and generate Session ID `58291`.
- [ ] Open Browser Tab 2 (Mobile or Incognito window) and enter Session ID `58291`.
- [ ] Both tabs instantly display the other device's floating emerald node inside their radar screen without requiring page reloads (`< 200ms` signaling response).

---

## Stage 4 (Day 4) - Drag-and-Drop File Upload Engine (`Max 10 Files`)

### 🎯 Daily Objective
Implement the file transfer pipeline allowing users to drag and drop or browse up to **10 files**, upload them to `/uploads/` via Express + `multer`, and notify recipient devices in real-time.

### 📦 Deliverables & Files to Modify/Create
- `src/routes/uploadRoutes.js` (Express `POST /api/upload` endpoint using `multer` configured with `limits: { files: 10 }` and custom UUID disk naming).
- `public/js/transferController.js` (Frontend drag-and-drop zone and click-to-browse event listeners on remote device nodes).
- `public/js/ui/progressRing.js` (Visual upload/download progress indicator overlaying the target avatar).

### 🛠️ Step-by-Step Execution
1. Attach dragover/drop event listeners to remote peer nodes inside `radarController.js`. If `event.dataTransfer.files.length > 10`, show a red/emerald warning toast rejecting the drop immediately.
2. Build `POST /api/upload`:
   - Validates `max 10 files`.
   - Saves files to `/uploads/<crypto.randomUUID()>.bin`.
   - Inserts transfer batch into `transfers` and file metadata into `files` with `expires_at = NOW() + 300 seconds`.
3. After successful upload, emit `transfer:init` via Socket.IO to the target `receiver_device_id` containing `transfer_id`, `files`, and `expires_at`.
4. Recipient device receives `transfer:init` and displays an incoming transfer notification card with file names, total size, and a download button.

### ✅ Day 4 Verification Checklist
- [ ] Dragging exactly 10 files onto a peer node uploads them cleanly and triggers an instant notification card on the target device.
- [ ] Dragging 11 files triggers an immediate client-side rejection toast without sending network requests.
- [ ] Inspecting `/uploads/` confirms files are stored with random UUID filenames.

---

## Stage 5 (Day 5) - 5-Minute Ephemeral Expiration & Cleanup Worker

### 🎯 Daily Objective
Implement the exact **5-minute (300 seconds) Time-To-Live (TTL)** expiration logic, live UI countdown timers, secure download streams, and the background cleanup worker.

### 📦 Deliverables & Files to Modify/Create
- `src/workers/cleanupWorker.js` (`setInterval` script running every 30 seconds querying expired records and deleting physical disk files).
- `src/routes/downloadRoutes.js` (Express `GET /api/download/:file_id` endpoint verifying existence and expiration before streaming).
- `public/js/ui/timerDisplay.js` (Real-time countdown badge `Expires in: mm:ss` updating every second on active transfer cards).

### 🛠️ Step-by-Step Execution
1. Build `cleanupWorker.js`:
   ```javascript
   const cleanExpiredFiles = () => {
     const expired = db.prepare('SELECT file_id, stored_name, transfer_id FROM files WHERE expires_at <= CURRENT_TIMESTAMP').all();
     for (const file of expired) {
       fs.promises.unlink(path.join(UPLOAD_DIR, file.stored_name)).catch(() => {});
     }
     db.prepare('DELETE FROM files WHERE expires_at <= CURRENT_TIMESTAMP').run();
     // Emit Socket.IO event to notify clients that files expired
   };
   setInterval(cleanExpiredFiles, 30 * 1000);
   ```
2. In `timerDisplay.js`, calculate `remainingSeconds = Math.max(0, Math.floor((expiresAt - Date.now()) / 1000))`. When `0` is reached (or `file:expired` socket event is received), gray out the transfer card and change button text to `Expired (Purged)`.
3. In `downloadRoutes.js`, enforce `SELECT * FROM files WHERE file_id = ? AND expires_at > CURRENT_TIMESTAMP`. If missing or expired, return `410 Gone`.

### ✅ Day 5 Verification Checklist
- [ ] Upload a test file and observe the live countdown badge ticking down (`Expires in: 04:59` -> `04:58`...).
- [ ] Clicking Download before expiration cleanly streams the file with original filename and correct MIME type.
- [ ] Fast-forwarding time or waiting 5 minutes confirms the background worker deletes the physical file from `/uploads/` and invalidates the download link.

---

## Stage 6 (Day 6) - Polish, Micro-Animations, PWA & Mobile Responsiveness

### 🎯 Daily Objective
Elevate the application's user experience to feel truly premium. Add sound cues, mobile sheet dialogs, dark/light theme toggles, and Progressive Web App (PWA) capabilities.

### 📦 Deliverables & Files to Modify/Create
- `public/manifest.json` & `public/sw.js` (PWA manifest and basic service worker enabling `📲 Install PWA` functionality).
- `public/js/ui/audioEffects.js` (Subtle Web Audio API or lightweight MP3 triggers for `peer_found` and `transfer_complete` sounds).
- `public/js/ui/themeManager.js` (Dark/light mode toggle connected to `localStorage` and Tailwind's `class="dark"` attribute).

### 🛠️ Step-by-Step Execution
1. Refine mobile touch interactions: clicking a peer node on smartphones opens a bottom sheet modal showing peer details, a `Send Files` button (`<input type="file" multiple>`), and active transfer history.
2. Build `sw.js` for offline caching of core static assets (`index.html`, `index.css`, `main.js`, icons) so the app can be installed to home screens.
3. Add subtle, satisfying sound feedback when a new peer joins the 5-digit session or when a transfer completes (toggleable via `⚙️ Settings`).

### ✅ Day 6 Verification Checklist
- [ ] Testing on responsive mobile viewports (`375px` iPhone width) shows zero horizontal overflow and clean bottom sheet modals.
- [ ] Clicking `📲 PWA` allows installing PortaSend as a standalone web app.
- [ ] Toggling Dark/Light theme transitions smoothly between deep emerald glass and crisp emerald/white light mode.

---

## Stage 7 (Day 7) - End-to-End Verification, Edge Cases & Deployment Guide

### 🎯 Daily Objective
Conduct exhaustive edge-case testing, handle network dropouts/reconnects gracefully, and document production deployment using PM2 or Docker.

### 📦 Deliverables & Files to Modify/Create
- `README.md` (Updated comprehensive project guide with setup instructions, tech stack highlights, and architectural diagrams).
- `docs/deployment.md` (Production deployment guide covering PM2 cluster mode, Nginx reverse proxy, WebSocket upgrade headers, and `.env` production tuning).

### 🛠️ Step-by-Step Execution
1. Perform stress and edge-case testing:
   - Simulate network disconnection during a multi-file upload (`socket.on('disconnect')` cleanup).
   - Test simultaneous uploads between 3+ peers inside the same 5-digit session.
   - Verify zero file leakage: inspect `/uploads/` folder after running multiple 5-minute cycles.
2. Write production PM2 ecosystem configuration (`ecosystem.config.js`) and Nginx reverse proxy configuration template.
3. Finalize all documentation ensuring clean markdown syntax and alignment with actual implemented code.

### ✅ Day 7 Verification Checklist
- [ ] All 7 stages completed with 100% verification criteria met.
- [ ] Codebase is clean, well-commented, modularized, and free of lint/syntax errors.
- [ ] PortaSend runs reliably, securely, and beautifully, ready for real-world usage across any internet connection.
