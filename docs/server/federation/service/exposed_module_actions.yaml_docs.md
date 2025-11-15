# exposed_module_actions.yaml

## File Metadata
- **Path**: `server/federation/service/exposed_module_actions.yaml`
- **Size**: 2,357 bytes
- **Language**: yaml
- **Lines**: 97

## Source Code

```yaml
# List of loggable service actions

resource: federation:exposed_module
service: exposedModule

# Default sensitivity for actions
defaultActionSeverity: notice

# default severity for errors
defaultErrorSeverity: error

import:
  - github.com/cortezaproject/corteza/server/federation/types

props:
  - name: module
    type: "*types.ExposedModule"
    fields: [ ID, ComposeNamespaceID, ComposeModuleID, NodeID ]
  - name: update
    type: "*types.ExposedModule"
    fields: [ ID, ComposeNamespaceID, ComposeModuleID, NodeID ]
  - name: create
    type: "*types.ExposedModule"
    fields: [ ID, ComposeNamespaceID, ComposeModuleID, NodeID ]
  - name: delete
    type: "*types.ExposedModule"
    fields: [ ID, ComposeNamespaceID, ComposeModuleID, NodeID ]
  - name: filter
    type: "*types.ExposedModuleFilter"
    fields: [ query, sort, limit ]
  - name: node
    type: "*types.Node"
    fields: [ ID, Name ]

actions:
  - action: search
    log: "searched for modules"
    severity: info

  - action: lookup
    log: "looked-up for a {{module}}"
    severity: info

  - action: create
    log: "created {{module}}"

  - action: update
    log: "updated {{module}}"

  - action: delete
    log: "deleted {{module}}"

  - action: undelete
    log: "undeleted {{module}}"

errors:
  - error: notFound
    message: "module does not exist"
    severity: warning

  - error: invalidID
    message: "invalid ID"
    severity: warning

  - error: staleData
    message: "stale data"
    severity: warning

  - error: notUnique
    message: "node not unique"
    log: "used duplicate node TODO - {{module.NodeID}} for this compose module TODO - module.rel_compose_module"
    severity: warning

  - error: nodeNotFound
    message: "node does not exist"
    severity: warning

  - error: composeModuleNotFound
    message: "compose module not found"
    severity: "warning"

  - error: composeNamespaceNotFound
    message: "compose namespace not found"
    severity: "warning"

  - error: requestParametersInvalid
    message: "request parameters invalid"
    severity: "warning"

  - error: notAllowedToCreate
    message: "not allowed to create modules"
    log: "could not create modules; insufficient permissions"

  - error: notAllowedToManage
    message: "not allowed to manage this module"
    log: "could not manage {{module}}; insufficient permissions"


```



## Overview

List of loggable service actions

This file contains 97 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

