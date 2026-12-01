# Web-Based Feature Management System with Release Control Assistance

A centralized, low-latency feature toggle and release governance platform designed to decouple deployment from release. It enables granular canary rollouts, environment-specific targeting, and automated audit trails to ensure safe, controlled continuous delivery.

## Key Capabilities

* **Environment-Aware Flag Management:** Isolate and toggle features independently across `development`, `staging`, and `production` environments without code redeployments.
* **Release Control & Rollouts:** Support for boolean flags, attribute-based user targeting (user ID, tenant, role), and deterministic percentage-based canary rollouts.
* **Sub-Millisecond Evaluation:** In-memory caching via Redis to support high-throughput, low-latency flag evaluation at the application edge.
* **Auditability & Compliance:** Immutable, structured audit logging tracking all flag state changes, rollouts, and override histories.
* **Secure Access Control:** Role-Based Access Control (RBAC) with JWT authentication for administrative operations and release toggling.

## Architecture & Tech Stack

* **Backend:** FastAPI (Async Python)
* **Data Layer:** PostgreSQL (via SQLAlchemy 2.0 & Alembic)
* **Cache & State Store:** Redis
* **Validation & Settings:** Pydantic v2 & Pydantic-Settings
* **Authentication:** JWT (OAuth2 Password Bearer)

## License

Distributed under the Apache 2.0 License. See `LICENSE` for more information.
