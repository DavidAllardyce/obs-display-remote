# Church OBS Remote Control & Dual-Display Controller

A lightweight, mobile-friendly web remote control interface and multi-monitor projector launcher for **OBS Studio**, designed for church media teams and presentation environments where one screen faces the **Audience** and another serves **Back of House** (camera/control room preview).

It connects directly to OBS Studio over WebSockets (v5 API) and uses OBS Studio Mode under the hood so both screens operate independently—tapping a scene updates the **Audience** display immediately without swapping or interrupting the **Back of House** camera view.

---

## 🌟 Features

- **📱 Mobile-Friendly & PWA Ready**: Optimized for phones and tablets with double-tap prevention and home-screen installation support.
- **🎯 Direct 1-Tap Audience Control**: Clean scene grid where tapping any scene immediately updates the Audience display (`SetCurrentProgramScene`) without touching Back of House.
- **🔒 Independent Back of House Display & Auto-Restore Lock**: Keep Back of House pinned to your multi-camera scene (or any chosen default), with a dedicated **Change…** modal for rare manual switches and an **Auto-Restore Lock** that reverts accidental swaps if someone triggers a transition inside OBS.
- **🖼️ Lightweight Screen Thumbnail Previews**: Side-by-side snapshots of both the Audience and Back of House displays via `GetSourceScreenshot`, with configurable refresh intervals (`15s` / `30s` / `60s` / `On switch & Manual`) and automatic pause when the browser tab is hidden.
- **🖥️ Collapsible Display Setup & 2D Monitor Map**: Visualizes the Windows/OS monitor layout (`GetMonitorList` coordinates, including top/bottom and left/right setups) with 1-tap monitor assignment, **Swap Monitors**, **Swap Card Sides**, and a **Launch Displays** quick action.
- **🏷️ Custom Display Nicknames**: Assign friendly labels (e.g., *Sanctuary Back Wall*, *Control Room Cameras*) that update headers and launcher buttons automatically.
- **⚡ Reliable `localStorage` Persistence**: Remembers OBS IP/password, target monitors, mix types, display nicknames, card side order, default Back of House scene, and lock preference across sessions.
- **🔄 Auto-Reconnection & Live Status**: Visual connection status badge with automatic background reconnection retries if network connectivity drops.
- **🛠️ Zero Build Setup**: Pure client-side web application—just open `index.html` in a browser.

---

## 🚀 Dual-Display Workflow

1. **Audience Display**: Configured to project `OBS_WEBSOCKET_VIDEO_MIX_TYPE_PROGRAM` onto your audience monitor/projector. Tapping any scene card in the main grid switches this screen immediately.
2. **Back of House Display**: Configured to project `OBS_WEBSOCKET_VIDEO_MIX_TYPE_PREVIEW` onto your control room monitor.
   - Choose a **Default Scene** (such as your *All Cameras* scene) inside **Display Setup**.
   - Keep **Auto-restore if OBS swaps Back of House** enabled to prevent accidental swaps from OBS transitions.
   - Use the **Change…** button on the Back of House status card whenever you occasionally need to display a different scene there, and **Reset to Default** to return to your cameras.
3. **Dual-Screen Mode (Studio Mode)**: Handled automatically when launching a Preview mix or via the one-tap **Enable Dual-Screen Mode** banner if Studio Mode is turned off in OBS.

---

## 💻 Quick Start

### 1. Enable WebSocket Server in OBS Studio
1. Open **OBS Studio** (v28.0+ includes WebSocket v5 natively).
2. Go to **Tools** ➔ **WebSocket Server Settings**.
3. Ensure **Enable WebSocket server** is checked.
4. Note your **Server Port** (default is `4455`) and your **Server Password** (if configured).

### 2. Launch the Remote Interface
- Open [`index.html`](index.html) in any modern web browser on a device connected to the same local network as the OBS host computer.
- *(Optional)* Serve the project folder using any local HTTP server (e.g. `python -m http.server 8000`).

### 3. Connect & Configure Displays
1. Enter the local IP address and port of the computer running OBS (e.g. `192.168.1.50:4455`) and password (if set), then click **Connect**.
2. Open **Display Setup** (expanded automatically on first visit) to assign your Audience and Back of House monitors using the monitor map or dropdowns, set nicknames, and pick your default Back of House scene.
3. Tap **Launch Displays** to open both fullscreen projectors and begin switching Audience scenes.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
