# Runtime flow overview

This document sketches how the RobustToolbox runtime starts, loads shared data, and
keeps the simulation synchronized between the dedicated server and desktop client.
It focuses on the baseline configuration used by Space Station 14 content packs.

## High-level data path

```
Content packages → Resource/manifest loaders → Prototype & component registration
    → Entity & system managers (shared) → Server main loop
        → Network state replication → Client game-state buffering
            → Entity/scene graph updates → Rendering & UI composition
```

The shared libraries (`Robust.Shared`, `Robust.Shared.Maths`, `Robust.Shared.Scripting`, …)
provide the entity-component system, dependency injection, serialization, and
network abstractions that both runtime hosts use. Each host bootstraps an IoC
container, loads the same content assemblies, and then runs its own `GameLoop`
instance to advance simulation frames.

## Server startup sequence

1. **Entry point and IoC bootstrap** – `Robust.Server.Program.Main` parses command
   line arguments, initializes the dependency graph via `IoCManager`, registers
   server-specific services, and resolves `IBaseServerInternal` before deferring
   to `BaseServer.Start` and `BaseServer.MainLoop` for the rest of execution. 【F:Robust.Server/Program.cs†L18-L88】
2. **Configuration, networking, and resource mounts** – `BaseServer.Start` loads
   configuration files and environment overrides, initializes the task scheduler
   and Prometheus metrics, brings up the Lidgren networking stack, and mounts
   both game data and user data into the virtual file system. 【F:Robust.Server/BaseServer.cs†L214-L341】
3. **Content assemblies and shared data** – The mod loader discovers content DLLs,
   registers CVars, initializes the serializer and localization manager, and loads
   default prototypes before locking the mapped-string serializer so that entity
   and component names are stable for networking. 【F:Robust.Server/BaseServer.cs†L342-L436】
4. **Manager initialization** – Engine services such as the entity manager, map
   manager, game-state manager, replay recorder, script host, and prototype loader
   are initialized and informed that content has reached the `PostInit` run level.
   【F:Robust.Server/BaseServer.cs†L437-L521】
5. **Game loop wiring** – The server constructs a `GameLoop`, subscribes to its
   `Input`, `Tick`, and `Update` events, and toggles automatic pausing based on
   player connections. `MainLoop` runs until shutdown, then calls `Cleanup` to
   dispose of systems and stop networking. 【F:Robust.Server/BaseServer.cs†L522-L656】【F:Robust.Server/BaseServer.cs†L688-L756】

## Server frame stages

- **Input stage** – Processes console commands, incoming network packets, pending
  asynchronous tasks, and content-defined input hooks. 【F:Robust.Server/BaseServer.cs†L700-L715】
- **Tick stage** – Broadcasts pre-engine update hooks, synchronizes configuration
  CVars, advances timers, updates entities, and sends replicated states to
  connected players through the PVS system. 【F:Robust.Server/BaseServer.cs†L717-L742】
- **Frame/update stage** – Runs frame-level content hooks, emits watchdog and hub
  heartbeats, and updates metrics each iteration. 【F:Robust.Server/BaseServer.cs†L744-L754】

The `ServerGameStateManager` packages entity snapshots and delta updates for each
player based on their Potentially Visible Set, and handles acknowledgements or
full-state requests from clients. 【F:Robust.Server/GameStates/ServerGameStateManager.cs†L17-L71】

## Client startup sequence

1. **Launcher/setup pass** – `GameController.StartupSystemSplash` configures logging,
   loads client and shared CVars, mounts resources, and spawns a splash window
   before displaying the loading UI. 【F:Robust.Client/GameController/GameController.cs†L244-L366】
2. **Post-window initialization** – `StartupContinue` finalizes Clyde/OpenGL and
   audio initialization, loads optional Robust modules, discovers content
   assemblies, and brings the IoC-loaded services through the `PreInit`, `Init`,
   and `PostInit` run levels. 【F:Robust.Client/GameController/GameController.cs†L68-L206】
3. **Service warm-up** – Managers for networking, input, UI, entities, maps,
   placement, scripting, replay, localization, and rich text tags are initialized
   alongside the base client facade. Auto-connect options read from the manifest
   can trigger an immediate server connection. 【F:Robust.Client/GameController/GameController.cs†L206-L325】
4. **Game loop wiring** – The client creates its `GameLoop`, hooking `Input`,
   `Tick`, `Update`, and `Render` to dispatch input events, process network
   packets, apply game states, and drive Clyde rendering. 【F:Robust.Client/GameController/GameController.cs†L325-L426】【F:Robust.Client/GameController/GameController.cs†L508-L585】

## Client frame stages and state application

- **Input stage** – Collects OS/window events through Clyde, pumps incoming
  network packets, and runs asynchronous tasks queued onto the main thread. 【F:Robust.Client/GameController/GameController.cs†L512-L532】
- **Tick stage** – Executes content pre-/post-engine hooks, timers, and asynchronous
  tasks. In multiplayer, `ClientGameStateManager.ApplyGameState` advances the local
  simulation using server snapshots; in single-player it directly ticks the entity
  manager. 【F:Robust.Client/GameController/GameController.cs†L534-L575】
- **Update stage** – Updates WebView hooks, processes Clyde frame logic, advances
  placement helpers, entity frame updates, overlays, UI composition, and audio
  resource cleanup. 【F:Robust.Client/GameController/GameController.cs†L577-L647】
- **Render stage** – Increments the frame counter and asks Clyde to submit the
  render pass, respecting vsync or max-FPS settings derived from CVars. 【F:Robust.Client/GameController/GameController.cs†L353-L426】

`ClientGameStateManager` registers the same network message types as the server,
buffers snapshots with interpolation, tracks prediction state, and raises events
when entities enter or leave the PVS so client systems can respond. 【F:Robust.Client/GameStates/ClientGameStateManager.cs†L1-L120】

## Network handshake and simulation loop

1. The client entry point (`BaseClient.Initialize`) subscribes to network events,
   configures tick-rate synchronization, and manages transitions between lobby
   and in-game run levels. 【F:Robust.Client/BaseClient.cs†L22-L133】
2. When a connection succeeds, configuration CVars are synchronized before the
   player manager joins the session and Discord Rich Presence is updated. 【F:Robust.Client/BaseClient.cs†L134-L205】
3. The server’s `ServerGameStateManager.SendGameStateUpdate` packages entity state
   deltas per player and broadcasts them each tick. Clients acknowledge received
   sequences or request full states when necessary, allowing the server to stream
   missing entities. 【F:Robust.Server/GameStates/ServerGameStateManager.cs†L17-L71】
4. On the client, `ClientGameStateManager` queues incoming snapshots, merges them
   with prediction data, and applies component states during the tick stage while
   queuing outgoing input commands. 【F:Robust.Client/GameStates/ClientGameStateManager.cs†L1-L120】

This loop keeps both hosts deterministic: the server remains authoritative over
simulation state, while the client interpolates between confirmed snapshots and
locally predicted actions until the next authoritative update arrives.
