# Business Context

This repository is an open-source, single-home platform for monitoring and controlling residential solar-energy and HVAC equipment. It is developed and operated by its owner, rather than being designed as a multi-user or multi-home product.

## Purpose

The system provides two core areas of value:

1. **Unified monitoring:** Bring measurements from home equipment and external services into one platform, retain point histories, and make current and past values available together for inspection and comparison.
2. **Automation and control:** Apply manually prepared schedules and device-specific control logic to selected home equipment.

The monitoring platform covers energy generation, consumption, storage, and HVAC-related measurements, complemented by external information such as electricity prices, metering data, and weather forecasts.

The control side helps reduce the electricity bill. The operator decides how to balance running cost, equipment wear, and other considerations through the schedules; the repository does not provide a general optimization policy for these trade-offs.

Schedule execution is automatic, but schedule intent is user-defined. The level of automation and the role of schedules may differ between equipment types, so device-specific rules should be understood from the relevant code or component documentation.

## Scope and Boundaries

- The system records time-series data from local devices and external integrations, typically at five-minute intervals.
- It retains point histories so the operator can inspect and compare equipment behavior and electricity cost over time.
- It supports a single home. Separate homes or tenant-oriented operation are outside the current business scope.
- Detailed technical configuration is maintained directly in the database or configuration files.
- Detailed equipment behavior, control algorithms, assumptions, and safety constraints belong in component-level documentation rather than this overview.
