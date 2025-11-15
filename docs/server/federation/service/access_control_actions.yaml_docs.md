# access_control_actions.yaml

## File Metadata
- **Path**: `server/federation/service/access_control_actions.yaml`
- **Size**: 529 bytes
- **Language**: yaml
- **Lines**: 25

## Source Code

```yaml
# List of security/audit events and errors that we need to log

resource: federation:access_control
service: accessControl

# Default sensitivity for actions
defaultActionSeverity: notice

# default severity for errors
defaultErrorSeverity: alert

import:
  - github.com/cortezaproject/corteza/server/pkg/rbac

props:
  - name: rule
    type: "*rbac.Rule"
    fields: [ operation, roleID, access, resource ]

actions:
  - action: grant

errors:
  - error: notAllowedToSetPermissions
    message: "not allowed to set permissions"

```



## Overview

List of security/audit events and errors that we need to log

This file contains 25 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

