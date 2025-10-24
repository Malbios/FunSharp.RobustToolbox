### High-level context
- Robust Toolbox is the engine underpinning Space Station 14, so the rewrite has to cover shared engine services, a server runtime, and one or more client fronts while keeping the content repo integration story in mind.


- The current solution is split across many C# projects, including core engine layers (`Robust.Shared`, `Robust.Server`, `Robust.Client`) and supporting libraries (`Robust.Shared.Maths`, `Robust.Shared.Scripting`, `Robust.Serialization.Generator`, etc.), which provides a good guide for the scope of work your F# version must match functionally—even if perfect parity is not required.



### Rewrite roadmap

:::task-stub{title="Phase 1 – Audit the existing C# solution"}
1. Catalogue every project in the C# solution (server, client, shared layers, math/serialization helpers, analyzers, tooling) and note their responsibilities and dependencies.


2. Sketch the runtime flow from shared data structures through server systems to the client front end, leveraging the documentation cues in the repository README to keep the engine/content separation in view.


3. Flag external packages that you expect to keep (e.g., Lidgren networking, NetSerializer, XamlX, CefGlue) so you can plan interop or re-implementation work later.


:::

:::task-stub{title="Phase 2 – Establish the F# solution skeleton"}
1. Decide on the .NET target, compiler options, and build tooling for the F# rewrite, and create a new solution that mirrors the high-level server/client/shared split discovered in Phase 1.


2. Add baseline build scripts (or adapt existing MSBuild props) so you can compile and run the bare-bones F# projects without ported code.
3. Introduce lightweight smoke-test harnesses or sample scenarios aligned with your experimentation goals rather than exhaustive regression suites.
:::

:::task-stub{title="Phase 3 – Port shared foundations first"}
1. Recreate the reusable math, serialization, and scripting utilities (currently under projects such as `Robust.Shared.Maths`, `Robust.Shared.Scripting`, and `Robust.Serialization.Generator`) as idiomatic F# modules to unblock both server and client ports.


2. Build F# wrappers or bindings around third-party libraries that will remain in C# (e.g., Lidgren, NetSerializer, XamlX, CefGlue) so higher layers can call them naturally.


3. Validate the foundational code with quick benchmarks or integration smoke tests to ensure it remains “not vastly less performant,” aligning with your stated priorities.
:::

:::task-stub{title="Phase 4 – Rebuild the runtime layers iteratively"}
1. Port the shared engine layer (`Robust.Shared`) into an F# core library, emphasizing type-safe messaging, entity/component systems, and configuration primitives that both sides depend on.


2. Reimplement the server (`Robust.Server`) and client (`Robust.Client`, `Robust.Client.WebView`, `Robust.Client.Injectors`, etc.) as F# applications, reusing the foundational modules and external bindings you introduced earlier.


3. Bring over supporting tools (packaging, analyzers, loaders) only as needed for your architecture practice, opting for manual validation or runtime demos instead of exhaustive parity tests.
:::

### Proposed F# solution layout
- `FunSharp.Engine.Core` – Replaces `Robust.Shared`, hosts entity/component systems, configuration, shared utilities.


- `FunSharp.Engine.Maths` – Replaces `Robust.Shared.Maths` with F#-friendly numerics and geometry helpers.


- `FunSharp.Engine.Serialization` – Consolidates serialization and scripting support inspired by `Robust.Shared.Scripting` and `Robust.Serialization.Generator` while embracing F# type providers or DU-based codecs.


- `FunSharp.Server` – F# server host that depends on the core library and networking bindings, analogous to `Robust.Server` with room for experimentation.


- `FunSharp.Client.Desktop` – F# client using Avalonia or another UI stack, consolidating functionality from `Robust.Client`, `Robust.Client.WebView`, and injector/name-generator utilities.


- `FunSharp.Tooling` – Optional project for packaging/analyzer equivalents, only if you want to explore compiler tooling or build-chain experiments later.



This structure preserves the functional boundaries of the original engine while giving you the freedom to explore idiomatic F# architecture and lean validation practices.

