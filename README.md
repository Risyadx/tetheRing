<p align="center">
  <img src="tetheRing_with_router.png" alt="tetheRing" width="140" />
</p>

<h1 align="center">tetheRing</h1>

<p align="center">
  <strong>An invisible, encrypted Ethernet cable between you and your friends — no accounts, no servers to rent, no port-forwarding headaches.</strong>
</p>

<p align="center">
  <em>Free &amp; built for friends. If tetheRing saved your game night:</em><br /><br />
  <a href="https://saweria.co/risyadrr" target="_blank">
    <img src="saweria.png" alt="Support on Saweria" height="48" />
  </a>
</p>

---

### Wait, what actually is this?

Remember the good old days of hauling laptops over to a friend's house so everyone could plug into the same Wi-Fi router and play LAN games together?

**tetheRing** does the exact same thing, except over the internet.

Think of it like a **private virtual living room**:
- When you **Host** a room, tetheRing creates a temporary virtual network adapter on your Windows PC and gives you a private LAN address (`for example: 10.42.0.1`).
- You get a short 8-character **Room Code** (like `R7K2-9MXP`) and send it to your friends on Discord/WhatsApp.
- When your friends **Join**, they get `10.42.0.2`, `10.42.0.3`, and so on (up to 8 players per room).
- To Windows and your games, it looks like everyone is sitting on the same couch plugged into the exact same router.

No sign-ups. No subscriptions. No touching your router settings.

---

### How does the connection work? (No networking degree required)

- **Direct P2P (Green dot):** Think of this as a private express lane straight from your PC to your friend's PC. Lowest ping, end-to-end encrypted.
- **Relay Fallback (Purple dot):** Sometimes strict campus Wi-Fi, mobile hotspots, or ISP routers block direct lanes. When that happens, tetheRing automatically takes a free encrypted detour so you can still play without doing anything.

---

### Cool Stuff Inside

- **Single Standalone `.exe`:** Download, double-click, play. No installer, no extra runtimes needed.
- **Clean Translucent UI:** Lightweight window that blends naturally with your desktop wallpaper (including Wallpaper Engine).
- **Smoother Game Traffic:** Dedicated low-latency UDP path for real-time game packets to keep matches responsive.
- **Password, 1-Click Room Lock & Kick Control:** Protect your lobby with a password, lock the room with one click once everyone is in (while still allowing disconnected friends to auto-reconnect), or kick unwanted players if you're the Host.
- **Faster Room Code, Quick IP Copy & Live Ping:** Auto-formats Room Codes (`RXXX-XXXX`) with a one-click **Paste** button, one-click virtual IP copying, real-time ping & `DIRECT` / `RELAY` tracking, and member status tooltips (`You`, `Direct P2P`, `Relay`).
- **Auto-Reconnect:** Brief Wi-Fi hiccup? tetheRing automatically reconnects and keeps your virtual IP so you don't lose your spot.
- **Mini Room Chat, Pings & Quiet Mode:** Built-in chat plus 1-click **Ping** with multi-monitor floating notifications, and a **Quiet Mode** toggle in the `⋯` menu to mute non-essential popups while keeping critical alerts visible.
- **Discord Rich Presence:** Automatically shares your tetheRing room status, nickname, and supported game activity (with game icons and live server names for SA-MP & MTA) on Discord — toggle it on or off anytime in the `⋯` menu.
- **Zero Idle CPU & System Tray Friendly:** Hit `—` to tuck tetheRing neatly into your taskbar tray with 0% idle CPU while you game, and clean virtual adapter/firewall teardown on exit.
- **Chill Update Checker (`⋯` Menu):** Silently checks for newer releases on startup without ever forcing you to update. Download only when *you* feel like it.

---

### Quick Start (Takes ~30 Seconds)

#### 1. Download
Grab **`tetheRing.exe`** from the [**Latest Release**](https://github.com/Risyadx/tetheRing/releases/latest).

#### 2. Host a Room
1. Open `tetheRing.exe` (click **Yes** on the Windows Admin prompt — needed to create the virtual LAN adapter).
2. Stay on the **Host** tab, fill in your nickname (optional password if you want), and hit **Create Room**.
3. Click **Copy Code** and send it to your friends.
4. Start a LAN world in your game (e.g., *Minecraft*, *Stardew Valley*, *Terraria*, *Factorio*, or any LAN-capable game).

#### 3. Join a Room
1. Open `tetheRing.exe`, switch to the **Join** tab, paste the Room Code (and password if locked), and hit **Join Room**.
2. Once the room is found, type your nickname and hit **Join LAN**.
3. In your game, open **Join LAN / Direct Connect** and type the **Host's Virtual IP** shown in the room (for example `10.42.0.1` — click any IP in tetheRing to copy it, plus add the game port if your game asks for one).

That's it. You're in.

---

### Optional: Installing `tetheRing_Cert.cer`

Because `tetheRing` is an indie app signed with a personal code-signing certificate (`CN=Risyad, O=tetheRing`) rather than a pricey corporate certificate, Windows SmartScreen might ask *"Are you sure?"* the first time you run it.

You can simply click **More info → Run anyway**, **OR** (totally optional) install **`tetheRing_Cert.cer`** from the Release page if you want Windows to recognize the signature automatically:
1. Double-click `tetheRing_Cert.cer` → **Install Certificate**.
2. Choose **Current User** → **Place all certificates in the following store** → **Browse** → **Trusted Root Certification Authorities**.
3. Click **Next → Finish**.

---

### Support tetheRing

tetheRing is completely free, peer-to-peer, and has no subscriptions or paywalls. If you'd like to buy the developer a coffee or help cover future updates and code-signing certificates, you can support the project here:

- **Saweria:** [saweria.co/risyadrr](https://saweria.co/risyadrr)

---

### Quick FAQ

- **Why does it ask for Administrator permission?**
  Just like plugging in a physical USB Ethernet adapter, Windows requires admin rights to spin up the virtual LAN adapter (`10.x.0.x`) and allow LAN game traffic through Windows Firewall. When you click **Disconnect** or close the app, the adapter shuts down cleanly.
- **Does this work with any game?**
  If the game supports **LAN play** or **Direct IP Connect** on Windows, it should work right out of the box.
- **Do I have to update every time a new version drops?**
  Nope! The `⋯` menu will quietly let you know if there's a newer release, and you can grab it whenever you want.

---

Made with Rust by **Risyad** · Windows 10/11 (x64)
