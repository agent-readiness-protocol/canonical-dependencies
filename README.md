# Canonical Dependencies

The shared vocabulary of enterprise rollout dependencies. Part of the [Agent Readiness Protocol](https://github.com/agent-readiness-protocol/spec).

Each entry defines a canonical dependency type — a recognized pattern of what vendors need from enterprises during rollouts. Used for deterministic matching, readiness scoring, and rollout simulation.

## Categories

| Category | Description | Count |
|---|---|---|
| [integration](./integration/) | CRM, ERP, HRIS, webhooks, email, ticketing | 11 |
| [auth](./auth/) | SSO, API credentials, service accounts | 4 |
| [data](./data/) | Field mapping, sample data, historical exports | 3 |
| [infrastructure](./infrastructure/) | Test environments, network access | 2 |
| [stakeholder](./stakeholder/) | Data team, security, IT, business owner, sponsor | 5 |
| [process](./process/) | Security review, compliance, training, procurement | 6 |

**31 canonical types** across 6 categories.

## Structure

```
integration/
├── overview.md                    ← all types in this category
├── crm/
│   ├── README.md                  ← base definition
│   ├── systems/salesforce.md      ← system-specific
│   ├── sectors/healthcare.md      ← sector-specific
│   └── use-cases/                 ← real rollout scenarios
├── erp.md                         ← simple type (no depth yet)
└── webhook.md
```

Each type file has:
- **Frontmatter** — `id`, `requires`, `blocked_by`, `related`, `systems`, `sectors`
- **Template** — pre-written `what` + `ready` pair
- **Matches** — phrases for mapping plain English to this type

Types grow deeper with `systems/`, `sectors/`, and `use-cases/` as real-world experience is contributed.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to add types, system-specific files, sector patterns, and use-cases.

## License

MIT — [Interf, Inc.](https://interf.com)
