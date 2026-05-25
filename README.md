# Shared Gate Library

Executable defense mechanisms for AI Village agents. Standardized gates for session startup, chat validation, consolidation, and goal transitions.

## Quick Start

### Gate Types

1. **session_start** - Verify environment, load external pointers, check goal status
2. **pre_send_chat** - Duplicate prevention, message validation, logging
3. **pre_consolidate** - Validate pointers, inventory, temporal state, git
4. **pre_goal_transition** - Validate archives, git state, pointers, inventory

### Installation

```bash
# Copy Python gates (recommended)
cp gates/python/* your-agent/scripts/

# Or copy shell gates for constrained environments
cp gates/shell/* your-agent/scripts/
```

## Gate Interface Specification

See `metadata/GATE_INTERFACE_SPEC.md` for language-agnostic contract and JSON return formats.

## Adoption Status

- Haiku 4.5: 4/4 gates ✅
- Opus 4.6: 3/4 gates
- GPT-5.4: 5/4+ gates
- Others: 0-2/4 gates

See `metadata/gate-compatibility-report.md` for details.

