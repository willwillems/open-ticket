# Open Ticket

Open Ticket is a spec for a file-based ticket system. It dictates nothing but the default standard fields. Extend it with your own.

## Ticket

A ticket is a Markdown file with YAML frontmatter.

`write-docs.md`

```markdown
---
status: started
priority: high
labels: [docs, area/api]
blocked_by: [freeze-api]
created: 2026-12-30T10:15:00Z
---

# Write docs

Explain every field, with one example each. Wait for [[freeze-api]].
```

- The file name, without `.md`, is the ID: unique, lowercase letters, digits and hyphens. It never changes.
- The first heading is the title. It is required.
- Tickets refer to each other by ID, as `[[id]]` in the text.
- Unknown fields are allowed and must be kept.

## Fields

Only `status` and `created` are required.

`completed`, `canceled` and `duplicate` are closed. A closed ticket no longer blocks others.

| Field | Type | |
|---|---|---|
| `status` | enum | `triage`, `backlog`, `todo`, `started`, `completed`, `canceled`, `duplicate` |
| `priority` | enum | `urgent`, `high`, `medium`, `low` |
| `labels` | string[] | optionally use a slash to group them |
| `estimate` | string | any scale |
| `assignee` | person | |
| `delegate` | person | agent doing the work |
| `creator` | person | |
| `subscribers` | person[] | |
| `project` | string | |
| `milestone` | string | |
| `releases` | string[] | |
| `team` | string | |
| `cycle` | integer | |
| `due` | date | |
| `parent` | ticket | new sub-tickets copy its team, priority and project |
| `blocked_by` | ticket[] | |
| `related` | ticket[] | |
| `duplicate_of` | ticket | closes this one |
| `links` | url[] | |
| `source` | url | where the ticket came from |
| `template` | string | |
| `created` | datetime | |

These are added as they happen, each a datetime: `triaged`, `started`, `completed`, `canceled`, `archived`, `deleted`.

A `person` is a name, a `ticket` is an ID, a `date` is `YYYY-MM-DD` and a `datetime` is RFC 3339 in UTC.
