# Architecture

> Maintain this as a description of the current implementation, not a changelog.

## Overview

Describe the app's purpose, platform, main technologies, and important runtime constraints.

## Module map

```text
.
├── app/src/main/
│   ├── java/       # Kotlin source, grouped by responsibility
│   └── res/        # Android resources
├── docs/           # Stable behavior and interface documentation
└── .github/        # CI workflows
```

Replace this starter map with the real package and module layout as the project grows.

## Core components

Document each component's responsibility and the boundary it owns. Keep UI, domain logic, persistence, and Android platform adapters separate.

## Data and control flow

Describe how user actions move through the app, how state is persisted, and how background or system events are handled.

## Persistence and lifecycle

Document stored state, migration behavior, process-death recovery, and device reboot recovery.

## Important decisions

Record current architectural decisions and their reasons. Remove outdated decisions instead of appending history.
