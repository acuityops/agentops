# Database tables — counts and top 10 rows

Generated: 2026-07-18 02:45 UTC

- Database: `acuity_agents`
- User: `acuity_g_e7d4ae7b`

## Summary

- Tables: **10**

| Table | Rows |
| --- | ---: |
| `public.accounts` | 5 |
| `public.agents` | 6 |
| `public.audit_events` | 5 |
| `public.customers` | 4 |
| `public.grants` | 4 |
| `public.integrations` | 5 |
| `public.invoices` | 5 |
| `public.run_logs` | 6 |
| `public.tasks` | 6 |
| `public.workspaces` | 4 |

Total rows: **50**

## `public.accounts` (5 rows)

| id | customer_id | display_name | region | status |
| --- | --- | --- | --- | --- |
| 1 | 1 | Acme Production | us-east-1 | active |
| 2 | 1 | Acme Staging | us-west-2 | active |
| 3 | 2 | Northwind Main | eu-west-1 | active |
| 4 | 3 | Beacon Clinical | us-east-1 | active |
| 5 | 4 | Orbit Sandbox | ap-southeast-1 | trial |

## `public.agents` (6 rows)

| id | workspace_id | name | role | busy |
| --- | --- | --- | --- | --- |
| 1 | 1 | Ada | implementer | False |
| 2 | 1 | Blake | reviewer | True |
| 3 | 2 | Casey | implementer | False |
| 4 | 3 | Drew | data | False |
| 5 | 3 | Ellis | sre | True |
| 6 | 4 | Fin | writer | False |

## `public.audit_events` (5 rows)

| id | actor | action | entity_type | entity_id | details | created_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | sunny | grant.approve | task | 1 | {"perms": ["db.read"]} | 2026-07-18T01:39:27.948578+00:00 |
| 2 | system | role.create | grant | 1 | {"role": "acuity_g_demo"} | 2026-07-18T01:39:27.948578+00:00 |
| 3 | blake | task.review | task | 2 | {"decision": "approve"} | 2026-07-18T01:39:27.948578+00:00 |
| 4 | drew | integration.connect | integration | 4 | {"provider": "slack"} | 2026-07-18T01:39:27.948578+00:00 |
| 5 | system | invoice.issue | invoice | 4 | {"amount_cents": 89900} | 2026-07-18T01:39:27.948578+00:00 |

## `public.customers` (4 rows)

| id | name | email | plan | created_at |
| --- | --- | --- | --- | --- |
| 1 | Acme Robotics | ops@acme.example | pro | 2026-07-18T01:39:27.948578+00:00 |
| 2 | Northwind Labs | cto@northwind.example | team | 2026-07-18T01:39:27.948578+00:00 |
| 3 | Beacon Health | data@beacon.example | enterprise | 2026-07-18T01:39:27.948578+00:00 |
| 4 | Orbit Media | dev@orbit.example | free | 2026-07-18T01:39:27.948578+00:00 |

## `public.grants` (4 rows)

| id | task_id | permissions | status | created_at |
| --- | --- | --- | --- | --- |
| 1 | 1 | ["db.connect", "db.read", "dispatch.run"] | active | 2026-07-18T01:39:27.948578+00:00 |
| 2 | 2 | ["repo.write", "dispatch.run"] | revoked | 2026-07-18T01:39:27.948578+00:00 |
| 3 | 4 | ["db.connect", "db.read", "db.write"] | active | 2026-07-18T01:39:27.948578+00:00 |
| 4 | 5 | ["db.connect", "dispatch.run"] | pending | 2026-07-18T01:39:27.948578+00:00 |

## `public.integrations` (5 rows)

| id | account_id | provider | status | config |
| --- | --- | --- | --- | --- |
| 1 | 1 | github | connected | {"org": "acuityops"} |
| 2 | 1 | postgres | connected | {"host": "127.0.0.1", "port": 5434} |
| 3 | 3 | github | connected | {"org": "beacon-health"} |
| 4 | 3 | slack | connected | {"channel": "#agent-ops"} |
| 5 | 4 | notion | error | {"workspace": "orbit"} |

## `public.invoices` (5 rows)

| id | customer_id | amount_cents | currency | status | due_on |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 12900 | USD | paid | 2026-07-08 |
| 2 | 1 | 12900 | USD | open | 2026-08-07 |
| 3 | 2 | 4900 | USD | paid | 2026-07-13 |
| 4 | 3 | 89900 | USD | open | 2026-08-01 |
| 5 | 4 | 0 | USD | void | 2026-07-18 |

## `public.run_logs` (6 rows)

| id | task_id | agent_id | level | message | logged_at |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | info | Dispatch approved — grant provisioned | 2026-07-18T01:39:27.948578+00:00 |
| 2 | 1 | 1 | info | LangChain agent started | 2026-07-18T01:39:27.948578+00:00 |
| 3 | 1 | 1 | progress | Inspecting Postgres schemas | 2026-07-18T01:39:27.948578+00:00 |
| 4 | 2 | 2 | info | Branch gitops pushed | 2026-07-18T01:39:27.948578+00:00 |
| 5 | 4 | 4 | warn | Row count query slow on metrics_daily | 2026-07-18T01:39:27.948578+00:00 |
| 6 | 6 | 6 | error | Blocked waiting on brand review | 2026-07-18T01:39:27.948578+00:00 |

## `public.tasks` (6 rows)

| id | workspace_id | title | status | priority |
| --- | --- | --- | --- | --- |
| 1 | 1 | List tables and row counts | in_progress | 1 |
| 2 | 1 | Create gitops branch | done | 2 |
| 3 | 2 | Wire Cursor sandbox | ready | 2 |
| 4 | 3 | Sync patient metrics view | in_review | 1 |
| 5 | 3 | Revoke stale db grants | ready | 3 |
| 6 | 4 | Draft changelog | blocked | 2 |

## `public.workspaces` (4 rows)

| id | account_id | name | slug | agent_backend |
| --- | --- | --- | --- | --- |
| 1 | 1 | Delivery | acme-delivery | langchain_http |
| 2 | 1 | Platform | acme-platform | cursor_cloud |
| 3 | 3 | Data Plane | beacon-data | langchain_http |
| 4 | 4 | Content Ops | orbit-content | cursor_cloud |
