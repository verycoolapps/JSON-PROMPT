# Software and System Engineering Intelligence
## JSON PROMPT — FILE 23

> *Software architecture is the set of decisions you make early that everything else depends on. A JSON spec for a software system must reflect the full weight of those decisions.*

---

## 1. ARCHITECTURE PATTERN SELECTION

Before specifying any software system, select the appropriate architecture pattern.

```json
{
  "architecture_selection_guide": {
    "MONOLITH": {
      "use_when": "Team < 10 engineers; well-understood domain; rapid prototyping; vertical SaaS",
      "advantages": "Simple deployment; shared memory; no network latency between modules; easy debugging",
      "risks": "Scaling the whole when only one part needs it; long-term coupling risk",
      "recommendation": "Modular monolith (clean bounded contexts) over big ball of mud"
    },
    "MICROSERVICES": {
      "use_when": "Team > 20 engineers; domain is complex; different scaling requirements per service; independent deployment needed",
      "advantages": "Independent scaling; independent deployment; technology diversity; team autonomy",
      "risks": "Distributed systems complexity; network latency; eventual consistency; debugging across services",
      "minimum_team_size": 3,
      "note": "Microservices should be chosen for organizational reasons, not technical ones"
    },
    "SERVERLESS": {
      "use_when": "Event-driven workloads; unpredictable traffic; stateless functions; cost-sensitive",
      "advantages": "Zero infrastructure management; automatic scaling; pay-per-use; rapid deployment",
      "risks": "Cold starts; vendor lock-in; local development complexity; statelessness constraint"
    },
    "EVENT_DRIVEN": {
      "use_when": "High throughput; async processing; audit trail requirements; complex workflows",
      "components": "Event bus (Kafka, RabbitMQ, Redis Streams); producers; consumers; event store"
    }
  }
}
```

---

## 2. SYSTEM ARCHITECTURE JSON

```json
{
  "system": {
    "identity": {
      "name": "TaskFlow — Enterprise Task Management Platform",
      "typology": "multi-tenant SaaS",
      "architecture_pattern": "modular_monolith",
      "rationale": "Team size 8; domain well-understood; MVP stage; microservices complexity not yet justified",
      "future_path": "bounded contexts designed for extraction to microservices when team reaches 25+"
    },
    "bounded_contexts": [
      {
        "name": "identity",
        "responsibility": "users, authentication, authorization, organizations",
        "owns_tables": ["users", "organizations", "memberships", "sessions", "api_keys"]
      },
      {
        "name": "projects",
        "responsibility": "projects, tasks, subtasks, comments, attachments",
        "owns_tables": ["projects", "tasks", "subtasks", "comments", "task_labels", "attachments"]
      },
      {
        "name": "notifications",
        "responsibility": "in-app notifications, email dispatch, push notifications",
        "owns_tables": ["notifications", "notification_preferences"],
        "external_dependencies": ["SendGrid (email)", "Firebase (push)"]
      },
      {
        "name": "billing",
        "responsibility": "subscriptions, invoices, payment methods",
        "owns_tables": ["subscriptions", "invoices", "payment_methods"],
        "external_dependencies": ["Stripe"]
      }
    ]
  }
}
```

---

## 3. FRONTEND SPECIFICATION

```json
{
  "frontend": {
    "framework": {
      "primary": "Next.js 15 with App Router",
      "language": "TypeScript 5.x (strict mode)",
      "rationale": "SSR for SEO where needed; RSC reduces client bundle; App Router enables streaming"
    },
    "state_management": {
      "server_state": "TanStack Query v5 (React Query) — data fetching, caching, invalidation",
      "client_state": "Zustand v4 — minimal global state (UI preferences, auth session)",
      "form_state": "React Hook Form + Zod — type-safe form validation",
      "rationale": "Avoid Redux overhead; server state and client state are fundamentally different problems"
    },
    "routing": {
      "strategy": "Next.js App Router file-system routing",
      "protected_routes": "Middleware-based auth checking before page render",
      "dynamic_routes": "/projects/[projectId]/tasks/[taskId]"
    },
    "ui_components": {
      "component_library": "shadcn/ui — copy-paste components, full ownership",
      "styling": "Tailwind CSS 4.x",
      "icons": "Lucide React",
      "rationale": "shadcn/ui avoids version lock-in; Tailwind enables rapid iteration"
    },
    "performance_requirements": {
      "core_web_vitals_targets": {
        "LCP_seconds": 2.5,
        "INP_ms": 200,
        "CLS": 0.1
      },
      "bundle_size_limit_initial_js_kb": 150,
      "image_strategy": "Next.js Image component with WebP/AVIF auto-conversion"
    }
  }
}
```

---

## 4. BACKEND SPECIFICATION

```json
{
  "backend": {
    "framework": {
      "language": "TypeScript",
      "runtime": "Node.js 22 LTS",
      "framework": "Fastify v5",
      "rationale": "Fastify is 3x faster than Express; TypeScript-first; schema-based request validation"
    },
    "api_design": {
      "style": "RESTful with OpenAPI 3.1 specification",
      "versioning": "URL path versioning — /api/v1/, /api/v2/",
      "authentication": "JWT (access token 15min) + refresh token (7 days, HTTP-only cookie)",
      "request_validation": "Zod schema — all inputs validated before business logic",
      "response_format": {
        "success": {"data": {}, "meta": {"total": 0, "page": 0, "per_page": 0}},
        "error": {"error": {"code": "ERROR_CODE", "message": "", "details": []}}
      }
    },
    "api_endpoints_summary": {
      "auth": [
        "POST /api/v1/auth/register",
        "POST /api/v1/auth/login",
        "POST /api/v1/auth/refresh",
        "POST /api/v1/auth/logout",
        "POST /api/v1/auth/forgot-password",
        "POST /api/v1/auth/reset-password"
      ],
      "projects": [
        "GET /api/v1/projects",
        "POST /api/v1/projects",
        "GET /api/v1/projects/:id",
        "PUT /api/v1/projects/:id",
        "DELETE /api/v1/projects/:id",
        "GET /api/v1/projects/:id/tasks"
      ],
      "tasks": [
        "GET /api/v1/tasks/:id",
        "POST /api/v1/projects/:projectId/tasks",
        "PUT /api/v1/tasks/:id",
        "PATCH /api/v1/tasks/:id/status",
        "DELETE /api/v1/tasks/:id"
      ]
    }
  }
}
```

---

## 5. DATABASE DESIGN

```json
{
  "database": {
    "primary_database": {
      "engine": "PostgreSQL 16",
      "hosting": "AWS RDS with Multi-AZ failover",
      "connection_pooling": "PgBouncer — pool size 25 per instance",
      "orm": "Drizzle ORM — type-safe, no magic, SQL-close"
    },
    "data_models": {
      "users": {
        "id": "UUID PRIMARY KEY DEFAULT gen_random_uuid()",
        "email": "VARCHAR(255) UNIQUE NOT NULL",
        "password_hash": "VARCHAR(255) NOT NULL",
        "display_name": "VARCHAR(100) NOT NULL",
        "avatar_url": "TEXT",
        "is_verified": "BOOLEAN DEFAULT FALSE",
        "created_at": "TIMESTAMPTZ DEFAULT NOW()",
        "updated_at": "TIMESTAMPTZ DEFAULT NOW()",
        "deleted_at": "TIMESTAMPTZ — soft delete"
      },
      "organizations": {
        "id": "UUID PRIMARY KEY",
        "name": "VARCHAR(100) NOT NULL",
        "slug": "VARCHAR(100) UNIQUE NOT NULL",
        "plan": "VARCHAR(50) NOT NULL — ['free','pro','enterprise']",
        "stripe_customer_id": "VARCHAR(255) UNIQUE",
        "owner_id": "UUID REFERENCES users(id)",
        "created_at": "TIMESTAMPTZ DEFAULT NOW()"
      },
      "projects": {
        "id": "UUID PRIMARY KEY",
        "organization_id": "UUID REFERENCES organizations(id) ON DELETE CASCADE",
        "name": "VARCHAR(200) NOT NULL",
        "description": "TEXT",
        "status": "VARCHAR(50) DEFAULT 'active' — ['active','archived','completed']",
        "color": "VARCHAR(7) — hex color for UI",
        "created_by": "UUID REFERENCES users(id)",
        "created_at": "TIMESTAMPTZ DEFAULT NOW()"
      },
      "tasks": {
        "id": "UUID PRIMARY KEY",
        "project_id": "UUID REFERENCES projects(id) ON DELETE CASCADE",
        "parent_task_id": "UUID REFERENCES tasks(id) — NULL for root tasks",
        "title": "VARCHAR(500) NOT NULL",
        "description": "TEXT",
        "status": "VARCHAR(50) DEFAULT 'todo' — ['todo','in_progress','review','done','cancelled']",
        "priority": "VARCHAR(20) DEFAULT 'medium' — ['low','medium','high','urgent']",
        "due_date": "DATE",
        "assignee_id": "UUID REFERENCES users(id)",
        "created_by": "UUID REFERENCES users(id)",
        "position": "FLOAT NOT NULL DEFAULT 0 — for drag-and-drop ordering",
        "created_at": "TIMESTAMPTZ DEFAULT NOW()",
        "updated_at": "TIMESTAMPTZ DEFAULT NOW()"
      }
    },
    "indexes": {
      "tasks_project_id_status": "CREATE INDEX ON tasks(project_id, status) — most common filter",
      "tasks_assignee_id": "CREATE INDEX ON tasks(assignee_id) WHERE deleted_at IS NULL",
      "users_email": "CREATE UNIQUE INDEX ON users(LOWER(email)) — case-insensitive lookup"
    },
    "caching": {
      "engine": "Redis 7",
      "strategy": "cache-aside pattern",
      "ttl_defaults": {
        "user_session": 900,
        "project_list": 60,
        "task_detail": 30
      }
    }
  }
}
```

---

## 6. AUTHENTICATION AND SECURITY

```json
{
  "security": {
    "authentication": {
      "method": "JWT + Refresh Token rotation",
      "access_token": {
        "algorithm": "RS256 (asymmetric — private key signs, public key verifies)",
        "expiry_seconds": 900,
        "storage": "memory / React state — NOT localStorage, NOT sessionStorage",
        "payload": ["sub (user_id)", "org_id", "roles", "iat", "exp"]
      },
      "refresh_token": {
        "storage": "HTTP-only Secure SameSite=Strict cookie",
        "expiry_days": 7,
        "rotation": "one-time use — new refresh token issued on each refresh"
      }
    },
    "authorization": {
      "model": "RBAC (Role-Based Access Control)",
      "roles": ["owner", "admin", "member", "viewer", "guest"],
      "implementation": "middleware checks role before controller execution"
    },
    "owasp_top10_mitigations": {
      "injection": "Parameterized queries via ORM (Drizzle) — no string concatenation",
      "broken_auth": "RS256 JWT, refresh rotation, session invalidation on password change",
      "xss": "React auto-escaping + Content-Security-Policy header",
      "idor": "Row-level authorization check — verify org membership before data access",
      "security_misconfiguration": "Helmet.js for security headers; no default credentials",
      "cryptographic_failures": "bcrypt (cost 12) for passwords; AES-256 for PII fields"
    },
    "rate_limiting": {
      "auth_endpoints": "5 requests per minute per IP",
      "api_endpoints": "100 requests per minute per authenticated user",
      "implementation": "Redis sliding window counter"
    },
    "secrets_management": {
      "development": ".env files — never committed; .gitignore enforced",
      "production": "AWS Secrets Manager or HashiCorp Vault",
      "rotation": "90-day rotation policy for all secrets"
    }
  }
}
```

---

## 7. INFRASTRUCTURE AND DEPLOYMENT

```json
{
  "infrastructure": {
    "cloud_provider": "AWS",
    "compute": {
      "web_tier": "ECS Fargate — containerized Node.js, auto-scaling 2–20 tasks",
      "scheduled_jobs": "ECS scheduled tasks for cron jobs (reports, cleanup)",
      "workers": "ECS Fargate + SQS for async processing"
    },
    "networking": {
      "load_balancer": "AWS ALB with HTTPS termination",
      "ssl_tls": "ACM managed certificates, TLS 1.3 minimum",
      "cdn": "CloudFront for static assets and API caching",
      "vpc": "Private subnets for database and workers; public subnets for ALB only"
    },
    "deployment": {
      "strategy": "blue-green deployment via ECS rolling update",
      "ci_cd": {
        "tool": "GitHub Actions",
        "pipeline": [
          "lint + typecheck",
          "unit tests",
          "integration tests (test database)",
          "build Docker image",
          "push to ECR",
          "deploy to staging",
          "smoke tests on staging",
          "manual approval gate",
          "deploy to production"
        ]
      },
      "rollback": "automated rollback if health check fails within 5 minutes of deploy"
    }
  }
}
```

---

## 8. OBSERVABILITY

```json
{
  "observability": {
    "logging": {
      "library": "Pino — structured JSON logs",
      "levels": ["error", "warn", "info", "debug"],
      "required_fields": ["timestamp", "level", "service", "request_id", "user_id", "duration_ms"],
      "destination": "AWS CloudWatch Logs",
      "retention_days": 90
    },
    "metrics": {
      "apm": "Datadog APM or AWS X-Ray",
      "custom_metrics": [
        "api.response_time.p50/p90/p95/p99",
        "tasks.created_per_minute",
        "auth.login_failures_per_minute",
        "db.query_duration.p95"
      ],
      "alerting_thresholds": {
        "api_error_rate_percent": 1.0,
        "api_p95_response_ms": 500,
        "cpu_utilization_percent": 80,
        "memory_utilization_percent": 85
      }
    },
    "tracing": {
      "implementation": "OpenTelemetry — vendor-neutral",
      "sampling_rate": "10% in production; 100% for error traces"
    }
  }
}
```

---

## 9. TESTING STRATEGY

```json
{
  "testing": {
    "strategy": "testing trophy (not pyramid) — integration tests are the primary layer",
    "unit_tests": {
      "tool": "Vitest",
      "scope": "pure business logic functions — no external dependencies",
      "coverage_target_percent": 90
    },
    "integration_tests": {
      "tool": "Vitest + Supertest",
      "scope": "API endpoints with real test database",
      "database": "Docker PostgreSQL 16 in test environment",
      "coverage": "all API endpoints and their error cases"
    },
    "e2e_tests": {
      "tool": "Playwright",
      "scope": "critical user journeys: login, create project, create task, complete task",
      "environment": "staging environment"
    },
    "security_tests": {
      "sast": "GitHub CodeQL on every PR",
      "dependency_scanning": "GitHub Dependabot weekly",
      "penetration_testing": "annual third-party pentest"
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
