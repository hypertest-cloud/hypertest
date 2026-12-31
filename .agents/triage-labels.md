# Triage labels

Canonical roles used by the skills, mapped to the strings in this repo's tracker. Edit the right column if the tracker already uses other names.

## State (exactly one per task)

| Role | Label / Status | Meaning |
|---|---|---|
| needs-triage | `needs-triage` | New; the maintainer has not evaluated it yet (default for anything agents file) |
| needs-info | `needs-info` | Waiting for more information |
| ready-for-agent | `ready-for-agent` | Fully specified; an agent can pick it up |
| ready-for-human | `ready-for-human` | Needs a human: judgment, external access, manual testing |
| in-progress | `in-progress` | Someone (human or agent) is working on it |
| done | closed issue (no label) | Finished |
| wontfix | `wontfix` | Will not be done; reason in a comment |

## Category (exactly one per task)

| Role | Label |
|---|---|
| bug | `bug` |
| enhancement | `enhancement` |

## Origin

| Role | Label | Meaning |
|---|---|---|
| agent-proposed | `agent-proposed` | Filed by an agent; always starts in `needs-triage` |
