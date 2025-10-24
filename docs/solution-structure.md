# RobustToolbox project catalog

This document lists every project in the repository and summarizes the role it plays in the overall solution. Where relevant, it also records notable project references so you can trace high-level dependencies at a glance.

## Core engine layer
- **Robust.Shared** (`Robust.Shared/Robust.Shared.csproj`)
  - Shared runtime library that implements the entity-component framework, IoC container, configuration, networking abstractions, resource systems, and other engine-wide services consumed by both client and server code.
  - References: `Robust.Shared.Maths`, `Lidgren.Network`, `NetSerializer` (submodule), providing numerics and networking primitives.
- **Robust.Shared.Maths** (`Robust.Shared.Maths/Robust.Shared.Maths.csproj`)
  - Math helpers for vectors, matrices, geometry boxes, angles, easing utilities, and other numerics primitives shared across the engine.
- **Robust.Shared.Scripting** (`Robust.Shared.Scripting/Robust.Shared.Scripting.csproj`)
  - Shared Roslyn-based scripting host that exposes script runtime helpers for embedding scripting support in both runtime hosts.

## Runtime hosts
- **Robust.Server** (`Robust.Server/Robust.Server.csproj`)
  - Dedicated server executable that boots the IoC container, loads shared assemblies, configures logging, and runs the main server loop defined on `IBaseServerInternal`.
  - References: `Robust.Shared`, `Robust.Shared.Maths`, `Robust.Shared.Scripting`, `Lidgren.Network`, `Robust.Packaging`.
- **Robust.Client** (`Robust.Client/Robust.Client.csproj`)
  - Desktop client executable that wires together network management, entity handling, UI subsystems, and state management through `BaseClient`.
  - References: `Robust.Shared`, `Robust.Shared.Maths`, `Robust.Shared.Scripting`, `Robust.LoaderApi` (submodule), `Lidgren.Network`, `OpenToolkit.GraphicsLibraryFramework`, `Avalonia.Base`, `Robust.Xaml`.
- **Robust.Client.WebView** (`Robust.Client.WebView/Robust.Client.WebView.csproj`)
  - Optional client front end that wraps CefGlue to provide an embedded Chromium-based UI integration for tooling and debugging.
  - References: `Robust.Client`, `cefglue` (submodule).

## Client build toolchain
- **Robust.Client.Injectors** (`Robust.Client.Injectors/Robust.Client.Injectors.csproj`)
  - MSBuild console utility that runs the XAML compilation pipeline via `CompileRobustXamlTask`, emitting generated UI code during builds.
  - References: `Robust.Xaml`, `XamlX.IL.Cecil` (submodule).
- **Robust.Client.NameGenerator** (`Robust.Client.NameGenerator/Robust.Client.NameGenerator.csproj`)
  - Source generator that bridges XamlX with the engine by creating partial classes and type-system shims for UI markup.
- **Robust.Xaml** (`Robust.Xaml/Robust.Xaml.csproj`)
  - XamlX customization layer that provides custom type resolution, markup extensions, and compiler integration tailored for Robust UI definitions.
- **Avalonia.Base** (`Avalonia.Base/Avalonia.Base.csproj`)
  - Minimal stub project that satisfies IDE heuristics expecting an Avalonia SDK, enabling Rider to provide XAML tooling support.

## Tooling, analyzers, and testing
- **Robust.Packaging** (`Robust.Packaging/Robust.Packaging.csproj`)
  - Command-line packaging utility that assembles client/server asset bundles via packaging helpers and graph builders.
- **Robust.Serialization.Generator** (`Robust.Serialization.Generator/Robust.Serialization.Generator.csproj`)
  - Incremental Roslyn generator that produces serialization boilerplate for data definitions and component states.
- **Robust.Shared.CompNetworkGenerator** (`Robust.Shared.CompNetworkGenerator/Robust.Shared.CompNetworkGenerator.csproj`)
  - Roslyn source generator that emits network state DTOs for components annotated with auto-networking attributes.
- **Robust.Analyzers** (`Robust.Analyzers/Robust.Analyzers.csproj`)
  - Custom Roslyn analyzers enforcing engine conventions such as dependency injection usage, prototype correctness, and serialization rules.
- **Robust.Analyzers.Tests** (`Robust.Analyzers.Tests/Robust.Analyzers.Tests.csproj`)
  - NUnit-based analyzer test suite validating each diagnostic and fixer provided by `Robust.Analyzers`.
- **Robust.UnitTesting** (`Robust.UnitTesting/Robust.UnitTesting.csproj`)
  - Shared integration testing harness that spins up client and server instances in-process to exercise the engine end-to-end.
- **Robust.Benchmarks** (`Robust.Benchmarks/Robust.Benchmarks.csproj`)
  - BenchmarkDotNet harness for profiling entity manager operations, serialization, numerics helpers, and other performance-critical systems.
- **Robust.Generators** (`Robust.Generators/Robust.Generators.csproj`)
  - Shared Roslyn helper library providing utilities and analyzers referenced by generator projects across the solution.
- **Robust.Generators.UnitTesting** (`Robust.Generators.UnitTesting/Robust.Generators.UnitTesting.csproj`)
  - Unit-test host for verifying generator output against `Robust.Generators` helpers and engine expectations.

## Third-party and forked dependencies tracked in-tree
- **Lidgren.Network** (`Lidgren.Network/Lidgren.Network.csproj`)
  - Forked Lidgren networking stack compiled with custom flags and internal access for Robust unit tests. Source resides in the `Lidgren.Network` submodule referenced by the project.
- **OpenToolkit.GraphicsLibraryFramework** (`OpenToolkit.GraphicsLibraryFramework/OpenToolkit.GraphicsLibraryFramework.csproj`)
  - In-tree copy of the GLFW bindings used to create and manage native windows and input for the client.

## External submodules referenced by the solution
The solution references several projects that are expected to be pulled in as submodules. They are empty in this checkout but represent required components of the build:
- **NetSerializer** (`NetSerializer/NetSerializer/NetSerializer.csproj`) – binary serialization library fork used by `Robust.Shared`.
- **Robust.LoaderApi** (`Robust.LoaderApi/Robust.LoaderApi.csproj`) – abstraction layer for loading content packs, referenced by the client.
- **XamlX** (`XamlX/src/...`) – upstream XamlX compiler providing IL back end used by UI build tooling.
- **CefGlue** (`cefglue/CefGlue/CefGlue.csproj`) – Chromium Embedded Framework bindings required by `Robust.Client.WebView`.
