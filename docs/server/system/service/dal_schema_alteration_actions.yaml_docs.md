# dal_schema_alteration_actions.yaml

## File Metadata
- **Path**: `server/system/service/dal_schema_alteration_actions.yaml`
- **Size**: 1,434 bytes
- **Language**: yaml
- **Lines**: 61

## Source Code

```yaml
# List of loggable service actions

resource: system:dal-schema-alteration
service: dalSchemaAlteration

# Default sensitivity for actions
defaultActionSeverity: notice

# default severity for errors
defaultErrorSeverity: alert

import:
  - github.com/cortezaproject/corteza/server/system/types

props:
  - name: dalSchemaAlteration
    type: "*types.DalSchemaAlteration"
    fields: [ ID ]
  - name: new
    type: "*types.DalSchemaAlteration"
    fields: [ ID ]
  - name: apply
    type: "[]uint64"
  - name: dismiss
    type: "[]uint64"
  - name: existing
    type: "*types.DalSchemaAlteration"
    fields: [ ID ]
  - name: filter
    type: "*types.DalSchemaAlterationFilter"
    fields: [ alterationID, batchID, kind, deleted, completed ]

actions:
  - action: search
    log: "searched for matching dalSchemaAlterations"
    severity: info

  - action: apply
    log: "applied {{dalSchemaAlteration}}"
    severity: info

  - action: dismiss
    log: "dismissed {{dalSchemaAlteration}}"
    severity: info

  - action: lookup
    log: "looked-up for a {{dalSchemaAlteration}}"
    severity: info

errors:
  - error: notFound
    message: "dalSchemaAlteration not found"
    severity: warning

  - error: invalidID
    message: "invalid ID"
    severity: warning

  - error: notAllowedToManage
    message: "not allowed to manage DAL schema alterations"
    log: "failed to manage DAL schema alterations; insufficient permissions"

```



## Overview

List of loggable service actions

This file contains 61 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

