# dal_sensitivity_level_actions.yaml

## File Metadata
- **Path**: `server/system/service/dal_sensitivity_level_actions.yaml`
- **Size**: 1,930 bytes
- **Language**: yaml
- **Lines**: 83

## Source Code

```yaml
# List of loggable service actions

resource: system:dal-sensitivity-level
service: dalSensitivityLevel

# Default sensitivity for actions
defaultActionSeverity: notice

# default severity for errors
defaultErrorSeverity: error

import:
  - github.com/cortezaproject/corteza/server/system/types

props:
  - name: sensitivityLevel
    type: "*types.DalSensitivityLevel"
    fields: [ handle, ID ]
  - name: new
    type: "*types.DalSensitivityLevel"
    fields: [ handle, ID ]
  - name: update
    type: "*types.DalSensitivityLevel"
    fields: [ handle, ID ]
  - name: search
    type: "*types.DalSensitivityLevelFilter"
    fields: []

actions:
  - action: search
    log: "searched for sensitivityLevel"
    severity: info

  - action: lookup
    log: "looked-up for a {{sensitivityLevel}}"
    severity: info

  - action: create
    log: "created {{sensitivityLevel}}"

  - action: update
    log: "updated {{sensitivityLevel}}"

  - action: delete
    log: "deleted {{sensitivityLevel}}"

  - action: undelete
    log: "undeleted {{sensitivityLevel}}"

errors:
  - error: notFound
    message: "sensitivityLevel not found"
    severity: warning

  - error: invalidID
    message: "invalid ID"
    severity: warning

  - error: missingName
    message: "missing name"

  - error: invalidEndpoint
    message: "invalid DSN"
    severity: warning

  - error: staleData
    message: "stale data"
    severity: warning

  - error: existsEndpoint
    message: "sensitivityLevel with this DSN already exists"
    severity: warning

  - error: alreadyExists
    message: "sensitivityLevel by that DSN already exists"
    severity: warning

  - error: deleteInUse
    message: "failed to delete sensitivity level {{sensitivityLevel}} because it is in use by other resources"

  - error: notAllowedToManage
    message: "not allowed to Manage a sensitivityLevel"
    log: "failed to Manage a sensitivityLevel; insufficient permissions"

```



## Overview

List of loggable service actions

This file contains 83 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

