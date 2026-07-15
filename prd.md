# Product Requirements Document (PRD) - PortaSend

**Document Version:** 1.0.0  
**Project Name:** PortaSend (`Portable File Send using Temporary Cloud Session`)  
**Status:** Approved for Development  

---

## 1. Executive Summary & Product Vision

**PortaSend** is a sleek, web-based temporary cloud relay application designed to make transferring files between two or more computers across different locations and internet networks as effortless as local AirDrop/PairDrop. 

Unlike traditional LAN-bound file sharing tools (which fail when devices are on separate Wi-Fi networks, remote offices, or cellular data), PortaSend utilizes lightweight **Temporary Cloud Sessions** powered by a random **5-digit Session ID**. Users can drop up to **10 files simultaneously**, which are temporarily relayed through the Node.js server, stored in SQLite/disk, and automatically purged after exactly **5 minutes (300 seconds)**.

### Key Value Propositions
- **Zero Friction & No Registration**: No accounts, passwords, or OAuth setups. Open the web app, pair via a 5-digit number, and transfer instantly.
- **Cross-Network & Location Agnostic**: Works across office desktops, home laptops, mobile phones, and different ISPs anywhere over the internet.
- **Strict Ephemeral Storage (5-Minute TTL)**: Guaranteed privacy and zero server bloat; files exist only for the duration of the 5-minute window before permanent automated deletion.
- **Visual Delight**: A premium **Green Emerald (`#10b981`) glassmorphic UI** featuring concentric radar ripple animations that dynamically display discovered remote devices.

---

## 2. Target Audience & Core Use Cases

### Target Audience
- **Professionals & Remote Workers**: Need to quickly move a PDF or presentation from an office workstation to a personal laptop without logging into email or Google Drive on public/work machines.
- **Designers & Developers**: Sharing design prototypes, log files, or code archives (`.zip`) across multiple testing devices or with clients instantly.
- **Everyday Users**: Anyone wanting a fast, secure, temporary bridge between devices without leaving permanent digital footprints or consuming cloud storage quotas.

### Primary Use Cases
1. **Office to Home Bridge**: User opens PortaSend on PC A (Office), generates or views Session ID `48291`. User opens PortaSend on PC B (Home), inputs `48291`. Both devices appear on each other's radar. User drags 5 documents onto PC B's floating node; PC B downloads them instantly.
2. **Quick Multi-File Drop**: User drops 10 images into the drop zone for a colleague across town. Colleague receives a real-time notification with a live countdown (`Expires in: 04:32`) and downloads the bundle before expiration.

---

## 3. Detailed Functional Requirements

### 3.1 Device Identity & Radar Interface
- **Self-Identity Generation**: Upon opening the app, every client is assigned:
  - A unique `device_id` (UUID stored in `localStorage`).
  - A friendly auto-generated **Display Name** (e.g., `Emerald Cheetah`, `emenace`, `Quiet Falcon`) along with an edit icon `✏️` to allow instant renaming.
  - A device icon reflecting the user agent (Laptop/Desktop 💻, Smartphone 📱, or Tablet 📱).
- **Concentric Radar Ripple Screen**:
  - The UI centers around expanding, pulsing concentric circles (radar effect) anchored from the bottom-center or middle of the screen.
  - The local user's node is prominently displayed at the anchor point.
  - Remote devices connected to the same session float within the radar rings, displaying their friendly name, device icon, and connection status (`Active`, `Transferring...`).

### 3.2 Cross-Network Discovery: 5-Digit Session ID
- **Session Creation & Joining**:
  - By default or upon request, the user can create a **Session ID** which is a **Random 5-Digit Number** (`10000` to `99999`, e.g., `83921`).
  - Users on remote devices click the **Join Session** icon in the top header and enter the 5-digit code (or visit `portasend.app/?session=83921`).
  - Once joined, all devices in Session `83921` receive real-time Socket.IO presence updates and become visible on each other's radar.
- **Session Capacity & Behavior**:
  - A session can support multiple connected devices simultaneously.
  - If all devices disconnect from a 5-digit session, the session remains active in the database only until its associated files expire (5 minutes).

### 3.3 File Selection & Drag-and-Drop Engine
- **Multi-File Selection (Max 10 Files)**:
  - Users can select files by:
    1. Dragging and dropping files directly onto a remote device node inside the radar.
    2. Clicking a remote device node to trigger the native file selection dialog (`<input type="file" multiple>`).
  - **Enforced Limit**: Exactly **max 10 files** per transfer action. If a user drops 11 or more files, the UI immediately displays an alert toast rejecting the batch and instructing them to select up to 10 files.
- **Supported File Types**:
  - All file types (`*/*`) are permitted (Documents, Archives, Images, PDFs, Videos).

### 3.4 5-Minute Ephemeral Storage & Expiration (TTL)
- **Time-To-Live (TTL)**:
  - Every file uploaded begins an exact **5-minute (300 seconds)** lifecycle timestamped at the server (`expires_at = created_at + 300s`).
- **Live Countdown Timer**:
  - Recipient cards display a live countdown badge (`⏳ Expires in: 04:59`, decrementing every second via real-time WebSocket/local sync).
  - When the countdown reaches `00:00`, the file card visually transitions to an `Expired` state, graying out download links and disabling interaction.
- **Automated Server Cleanup**:
  - A background server scheduler runs every 30 seconds to permanently delete expired physical files from disk (`/uploads/`) and update SQLite records to prevent disk exhaustion.

### 3.5 Real-Time Progress & Status Notifications
- **Live Transfer Monitoring**:
  - During upload/download, a progress ring/bar overlays the target device avatar showing percentage (`68%`), transfer speed (`12.4 MB/s`), and estimated time remaining.
- **Audio & Visual Feedback**:
  - Subtle, satisfying micro-animations when devices discover each other (`ping` ring expansion).
  - Optional soft notification sound when a new transfer package is received or completed.

---

## 4. Non-Functional Requirements

### 4.1 Performance & Scalability
- **Low Latency Presence**: Socket.IO events for device discovery and session joining must reflect across clients in `< 200ms`.
- **Streaming Upload/Download**: Node.js backends must stream files cleanly to/from disk using buffers/streams without loading multi-hundred-megabyte files entirely into RAM.
- **File Size Caps**: Recommended maximum size limit per individual file is `500 MB` (configurable via environment variables `.env`).

### 4.2 Security & Privacy
- **No Original Filename Pathing on Server**: Uploaded files must be saved on disk with cryptographically secure random UUID filenames (`e.g., /uploads/9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d.bin`) while preserving original names and MIME types safely inside SQLite.
- **Directory Traversal Protection**: All paths sanitized using Node.js `path.resolve` and strict alphanumeric/UUID checks.
- **Auto-Sanitization**: All inputs (device display names, 5-digit session codes) must be sanitized against XSS and SQL Injection (enforced via SQLite prepared statements).

### 4.3 UI/UX & Aesthetics
- **Framework & Styling**: Built strictly with **Vanilla HTML/JS + Tailwind CSS**.
- **Color Palette**: Vibrant **Green Emerald** primary accents (`emerald-500: #10b981`, `emerald-600: #059669`, `emerald-400: #34d399`) paired with slate/zinc dark glassmorphic backgrounds (`bg-slate-900/80 backdrop-blur-md`).
- **Responsive Layout**:
  - **Desktop**: Full-screen radar ripple view with expandable side drawers for transfer history.
  - **Mobile**: Touch-optimized radar with clear bottom sheet modals for file acceptance and session entry.

---

## 5. Top Navigation & Header Specifications

The top-right header includes quick-action iconography consistent with modern design standards:
1. `👥` **Sessions (`/rooms`)**: Open modal to view current 5-digit Session ID, copy shareable link, or enter a new 5-digit code to switch sessions.
2. `🔗` **Pairing / Link**: Quick QR-code display for mobile pairing.
3. `📲` **PWA / App Info**: Instructions/prompt to install PortaSend as a Progressive Web App.
4. `🔔` **History & Transfers**: Drawer listing active, completed, and expired transfers within the session.
5. `⚙️` **Settings**: Toggle dark/light theme, change device display name, and set default download preferences.
6. `ℹ️` **About**: Display version, 5-minute ephemeral privacy pledge, and architecture summary.
