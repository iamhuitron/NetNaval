# 🏛️ NetNaval Architecture & System Topology

Desktop naval combat game (Battleship) with real-time LAN and P2P multiplayer, UDP peer discovery, TCP game synchronization, integrated chat, and adaptive CPU AI opponents. Built with Go 1.22, Wails v2 (Go-to-Web IPC bridge), React 18, TypeScript, and Tailwind CSS.

---

## 1. Technology Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Desktop Shell** | Wails v2 | Native OS webview integration with bi-directional Go/JS IPC runtime |
| **System Backend** | Go 1.22+ | Concurrent goroutine networking, TCP sockets, UDP broadcast, NAT traversal |
| **Networking** | UDP & TCP | UDP broadcast peer discovery (port 8888), TCP framed game packets (port 9999) |
| **P2P Traversal** | UPnP & NAT-PMP | Automated port forwarding mapping for online direct peer connections |
| **Frontend UI** | React 18 & TypeScript | Tactical naval radar UI, grid coordinates, audio soundscape, and chat sidebar |
| **Styling** | Tailwind CSS v3 | High-contrast military radar aesthetic with tactical HUD elements |

---

## 2. System Topology & Component Graph

```mermaid
flowchart TD
    subgraph Frontend["React 18 Desktop Frontend (frontend/src/)"]
        App["App Root (App.tsx)"]
        Board["Naval Combat Grid & Fleet Setup"]
        ChatUI["Real-time Tactical Chat Panel"]
        Lobby["LAN Room Discovery & Matchmaking"]
    end

    subgraph WailsBridge["Wails IPC Bridge"]
        Bindings["Go Struct Bindings & Event Bus (app.go)"]
    end

    subgraph GoBackend["Go System Backend (internal/)"]
        GameEngine["Game State Engine (internal/game/session.go)"]
        CPUAI["Adaptive AI Opponent (internal/game/cpu.go)"]
        CaptainPowers["Special Captain Abilities (internal/game/captain.go)"]
        Discovery["UDP Peer Discovery (internal/network/discovery.go)"]
        NetworkManager["TCP Packet Manager (internal/network/manager.go)"]
        NATTraversal["UPnP & NAT-PMP Router (internal/online/)"]
        ChatEngine["Chat Protocol Handler (internal/chat/chat.go)"]
    end

    subgraph Transport["Network Layer"]
        UDPLocal["Local Subnet (UDP Broadcast)"]
        TCPLink["Peer-to-Peer TCP Socket"]
    end

    Frontend <--> Bindings
    Bindings <--> GameEngine
    Bindings <--> Discovery
    Bindings <--> NetworkManager
    Bindings <--> ChatEngine
    GameEngine --> CPUAI
    GameEngine --> CaptainPowers
    Discovery <--> UDPLocal
    NetworkManager <--> TCPLink
    ChatEngine <--> TCPLink
    NATTraversal -.-> TCPLink
```

---

## 3. LAN Discovery & Multiplayer Handshake

```mermaid
sequenceDiagram
    autonumber
    actor PlayerA as Host (Player A)
    actor PlayerB as Guest (Player B)
    participant HostGo as Host Go Backend
    participant GuestGo as Guest Go Backend
    participant UI as React Tactical HUD

    PlayerA->>HostGo: Create LAN Lobby (Host Room)
    HostGo->>HostGo: Start listening on TCP port 9999
    HostGo->>HostGo: Broadcast UDP beacon on port 8888 ("NetNaval:Host:RoomCode")
    PlayerB->>GuestGo: Scan Local Network
    GuestGo->>GuestGo: Listen for UDP beacons on port 8888
    HostGo-->>GuestGo: UDP Broadcast received
    GuestGo-->>PlayerB: Display "Player A Room" in Lobby
    PlayerB->>GuestGo: Click "Join Match"
    GuestGo->>HostGo: Connect TCP socket (Handshake message)
    HostGo-->>GuestGo: Accept connection & sync random seed
    HostGo->>UI: Match started! Begin fleet placement phase
```

---

## 4. Directory Structure & Module Breakdown

```
netnaval/
├── app.go                    # Wails application controller and Go-to-JS exported methods
├── main.go                   # Desktop application entrypoint & window options
├── internal/                 # Go backend systems
│   ├── game/                 # Battleship domain logic
│   │   ├── session.go        # Turn-based game state machine, attack validation
│   │   ├── types.go          # Grid, Coordinate, Ship, and AttackResult structs
│   │   ├── cpu.go            # Hunt-and-target heuristic AI opponent
│   │   ├── captain.go        # Special captain abilities (radar recon, airstrike)
│   │   └── analytics.go      # Match duration, hit accuracy, and victory stats
│   ├── network/              # LAN networking
│   │   ├── discovery.go      # UDP broadcast beacon announcer and listener
│   │   ├── manager.go        # TCP socket listener, client connections, packet framing
│   │   └── messages.go       # Protocol message types (Fire, Hit, Chat, Resign)
│   ├── online/               # P2P and direct IP traversal
│   │   ├── upnp.go           # Universal Plug and Play automatic port mapping
│   │   ├── natpmp.go         # Apple/NAT-PMP port forwarding protocol
│   │   └── roomcode.go       # Encoded IP/Port alphanumeric room code generator
│   └── chat/                 # Real-time in-game messaging protocol
├── frontend/                 # React single-page frontend
│   ├── src/
│   │   ├── App.tsx           # Router and screen state (Menu, Setup, Game, Summary)
│   │   ├── components/       # Grid, radar animations, ship placement, audio controls
│   │   └── store/            # Client-side state management
│   ├── package.json          # Frontend dependencies (React, Lucide, Tailwind)
│   └── vite.config.ts        # Vite build tool configuration
├── wails.json                # Wails build manifest
└── go.mod                    # Go module dependencies
```
