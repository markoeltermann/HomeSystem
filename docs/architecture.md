# Architecture Context

This document is the umbrella architecture reference for the repository. It describes system structure, responsibilities, boundaries, and major data flows for AI agents and developers. Detailed device rules, algorithms, and component-specific behavior belong in sidecar specifications or documentation beside the relevant code.

## System Overview

The system is a .NET home-automation and monitoring platform for a single home. It collects measurements from physical equipment and external services, stores point histories, presents them through a web UI, and executes user-defined schedules against selected equipment.

The architecture is a small service-oriented system running on one Windows machine:

- Each deployable component runs as a Windows service.
- Services communicate synchronously over local HTTP APIs.
- There is no message broker, event bus, service discovery, or automatic deployment platform.
- Services are installed, configured, and updated manually.

## Core Concepts

The main abstractions are **devices** and **device points**.

- A **device** represents either physical equipment, such as ventilation or a heat pump, or a virtual source/controller, such as a weather forecast, electricity price service, schedule, or calculation.
- A **device point** represents one named value belonging to a device, such as temperature, setpoint, fan speed, battery state of charge, or a schedule control value.
- Device and point metadata is stored in PostgreSQL.
- Point time-series values are stored in the file-based **point value store**.
- A point's address or external key is stored with its `DevicePoint` database entry.
- Device connection details and external credentials are stored in the device's `Address` JSON value.

Schedules use the same device-and-point model as measured data:

- Schedule data is maintained through the web UI and stored as point values.
- Virtual control devices consume those schedule points as input.
- Schedule values are not a separate relational schedule model.

## Component Topology

### Web UI and BFF

The `Web` service is a singleton Windows service containing:

- A Blazor WebAssembly SPA.
- Bootstrap/Blazor UI components.
- A server-side ASP.NET Core BFF that exposes the UI's HTTP APIs.

The UI is used to:

- view point history and charts;
- edit inverter and heat-pump schedules;
- manage a limited set of runtime configuration values.

The BFF reads device metadata from PostgreSQL and accesses time-series values through `PointValueStoreConnector`.

### ValueReaderService

`ValueReaderService` is deployed in multiple Windows Service instances, normally one instance per `DeviceType`.

Each instance:

- reads only devices matching its configured device type;
- loads device and point metadata from PostgreSQL;
- executes the reader or runner registered for that device type;
- writes returned point values to the point value store;
- may perform control operations for virtual controller device types.

Value reader implementations can be:

- **pure readers**, which collect values from physical devices or external services;
- **calculators**, which derive point values from stored inputs;
- **virtual controllers**, which consume schedules and current point data before sending commands to equipment.

Control failures do not have a separate recovery policy. A subsequent scheduled run is expected to retry the operation. Persistent failures require manual intervention, with diagnostic information written to text-file logs.

Frequent-read logic exists for selected points, but is currently unused and has no defined future.

### PointValueStoreConnector

`PointValueStoreConnector` is a singleton Windows service and is the HTTP boundary for point-value storage.

It:

- resolves point metadata through PostgreSQL;
- reads and replaces time-series values in the file store;
- exposes the point-values API consumed by `ValueReaderService` and the Web BFF.

Application components should access the point value store through this API rather than depending on its file format or storage layout.

### Physical-device connectors

`BacnetConnector` and `SolarmanV5Connector` are singleton Windows services.

- `BacnetConnector` exposes BACnet point discovery and value reads.
- `SolarmanV5Connector` exposes inverter value reads/writes, schedule updates, settings updates, and time synchronization.

They are process boundaries for equipment-specific communication and are consumed by `ValueReaderService`.

## Data Flows

### Measurement flow

1. A `ValueReaderService` instance loads enabled devices of its configured type from PostgreSQL.
2. It loads the device points, data types, units, and enum mappings needed by the reader.
3. The reader obtains data from a connector, external API, or local calculation.
4. The worker normalizes returned values into point values.
5. Values are appended to the point value store directly for normal reads (legacy logic), or replaced through `PointValueStoreConnector` for readers that recalculate a time range.

Physical-device reads normally run on five-minute boundaries: `00:00`, `00:05`, `00:10`, and so on. Virtual devices use the cadence appropriate to their source; for example, weather data is usually refreshed daily.

### UI schedule flow

1. The UI requests schedule point values through the Web BFF.
2. The BFF reads the values from `PointValueStoreConnector`.
3. A user edits the schedule and submits it to the BFF.
4. The BFF expands the schedule into the stored time-series resolution and writes it through `PointValueStoreConnector`.
5. A virtual control device running in `ValueReaderService` consumes the schedule and relevant measurements.
6. The controller sends commands to the target equipment through a connector or external API.

### Point-read flow

The Web BFF treats `PointValueStoreConnector` as the time-series read boundary. The connector resolves the point's device and point metadata from PostgreSQL, reads the corresponding files, and returns values with unit and enum metadata.

## Persistence and Time Semantics

### PostgreSQL

PostgreSQL stores relational and configuration data, including:

- devices and their points;
- point data types, units, and enum members;
- runtime configuration points;
- inverter settings and job-related records.

EF Core with the Npgsql provider is used for data access.

The database is database-first. The schema has no repository-managed versioning mechanism: schema changes are made manually and the code model is updated through scaffolding.

### Point value store

The point value store is a file-based time-series store:

- values are organized by device and point;
- regular history is stored on five-minute intervals;
- hourly or 15-minute inputs are expanded so each covered five-minute interval receives the applicable value;
- older historical data may use longer intervals, with compatibility/fill behavior in the read layer;
- point timestamps are stored in UTC;
- the store can return the timestamps in both local and UTC time.

Backup, recovery, and retention mechanisms are outside the scope of this document.

## Configuration

Configuration has several distinct ownership locations:

| Configuration | Storage |
| --- | --- |
| Runtime-editable settings, such as whether cooling is enabled | PostgreSQL `configuration_point` rows |
| Technical service settings and endpoints | `appsettings.json` |
| Logging configuration | `nlog.config` |
| Device connection details, IP addresses, or external API credentials | `Device.Address` JSON |
| Device-specific point addresses or external keys | The individual `DevicePoint` row |

Do not move a setting between these locations without considering whether it is technical deployment configuration, operator-editable runtime state, device access information, or point mapping metadata.

## API and Client Conventions

- Internal service APIs are intended for communication inside the home-server environment.
- Kiota-generated clients are used for most internal APIs.
- Kiota-generated clients are also used for external APIs when a sufficiently high-quality OpenAPI specification is available.
- Generated client code should not be treated as hand-written architecture logic.

## Security Boundary

All component APIs are currently open HTTP APIs without application-level authentication or authorization. This is intentional only within the trusted, single-home deployment boundary:

- components may be accessible from the home LAN;
- no component may be exposed directly to the external internet;
- access to external services is authenticated by the relevant component using credentials stored for that integration.

Any future internet exposure requires a separately designed security boundary and must not rely on the current internal trust model.

## Deployment and Operations

- All services run on a single Windows machine.
- `BacnetConnector`, `PointValueStoreConnector`, `SolarmanV5Connector`, and `Web` run as singleton services.
- `ValueReaderService` runs as multiple instances, normally one per configured device type.
- Service installation, topology, and updates are managed manually.
- Service-specific configuration and service-instance naming must be maintained outside this umbrella document.
- Operational errors are written to text-file logs.
- There is no automated service deployment or configuration-management system.

## Technology Stack

- .NET
- ASP.NET Core
- Blazor WebAssembly
- Blazor Bootstrap
- PostgreSQL
- Entity Framework Core with Npgsql
- Kiota-generated API clients
- NLog
- Windows Services

## Documentation Rules

Keep this document compact and architectural. Detailed rules must remain with the component that owns them, including:

- device point mappings and address syntax;
- external API contracts;
- control and safety algorithms;
- schedule conversion rules;
- calculation formulas and assumptions;
- device-specific failure behavior;
- connector-specific protocols.

For a C# type with a sibling `{Name}.spec.md`, that sidecar specification is the source of truth for the component's business logic and constraints. Update the sidecar whenever the corresponding code behavior changes.
