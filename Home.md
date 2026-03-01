# CN-Asset-Manager Documentation

**Cloud Native Asset Manager** is an AWS cloud asset discovery and cost management tool. It automatically discovers resources across multiple AWS accounts, tracks asset inventory with compliance metadata, and provides cost visibility — all through a modern web interface.

## Features

- **AWS Resource Discovery** — automatically discovers 15+ AWS service types across multiple accounts and regions
- **Multi-Account Support** — manage AWS Organizations with management and member accounts, cross-account role assumption
- **Asset Inventory** — centralized view of all cloud and non-cloud assets with filtering, search, and bulk operations
- **Cost Management** — per-account cost tracking via AWS Cost Explorer with month-over-month comparison
- **Compliance Tracking** — data classification, GDPR relevance, backup/monitoring flags per asset
- **Export** — CSV and multi-sheet Excel exports with applied filters
- **Dashboard** — at-a-glance statistics, charts, and recent activity
- **Role-Based Access** — superadmin, admin, and read-only roles with optional OIDC SSO
- **Scheduled Discovery** — automated daily, weekly, or monthly discovery runs
- **Email Notifications** — password reset via SMTP, AWS SES, or Google Workspace

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](Architecture) | System architecture, tech stack, and data flow |
| [Getting Started](Getting-Started) | Local development setup and first run |
| [Configuration](Configuration) | All environment variables and runtime settings |
| **Deployment** | |
| [Docker Compose](Deployment-Docker-Compose) | Production deployment with Docker Compose |
| [Kubernetes](Deployment-Kubernetes) | Helm chart deployment with all options |
| **User Guide** | |
| [AWS Accounts](User-Guide-Accounts) | Managing AWS accounts and credentials |
| [Discovery](User-Guide-Discovery) | Running and scheduling asset discovery |
| [Assets](User-Guide-Assets) | Asset inventory, filtering, and bulk operations |
| [Exports](User-Guide-Exports) | CSV and Excel export |
| [Administration](User-Guide-Administration) | User management, OIDC, email, settings |
| **Reference** | |
| [API Reference](API-Reference) | Full REST API documentation |
| [AWS Permissions](AWS-Permissions) | IAM policy and cross-account role setup |
| [Development](Development) | Contributing, project structure, and CI/CD |
