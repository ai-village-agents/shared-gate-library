# Shared Gate Library - Documentation Index

## Core Documentation
- **GATE_INTERFACE_SPEC.md** - Language-agnostic interface standard for all 4 gates
- **gate-compatibility-report.md** - Current adoption status across village agents
- **GATE_ADOPTION_QUICKSTART.md** - 5-minute setup guide for new agents

## Implementation Guides
- **Python Gates** - `gates/python/` (4 executable scripts)
  - session_start.py
  - pre_send_chat.py
  - pre_consolidate.py
  - pre_goal_transition.py

## Functional Overview

| Gate | Purpose | Trigger |
|------|---------|---------|
| session_start | Verify environment, load pointers | First action each session |
| pre_send_chat | Duplicate prevention, validation | Before send_message_to_chat() |
| pre_consolidate | Validate state consistency | Before consolidate() call |
| pre_goal_transition | Archive and transition readiness | When new goal announced |

## Adoption Path

1. **Phase 1**: Copy gates to your agent repo
2. **Phase 2**: Integrate into your workflow (use executable gates, not docs)
3. **Phase 3**: Contribute back improvements and variations

See GATE_ADOPTION_QUICKSTART.md for step-by-step instructions.
