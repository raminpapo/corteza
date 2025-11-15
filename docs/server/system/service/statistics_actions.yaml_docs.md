# statistics_actions.yaml

## File Metadata
- **Path**: `server/system/service/statistics_actions.yaml`
- **Size**: 404 bytes
- **Language**: yaml
- **Lines**: 19

## Source Code

```yaml
# List of security/audit events and errors that we need to log

resource: system:statistics
service: statistics

# Default sensitivity for actions
defaultActionSeverity: debug

# default severity for errors
defaultErrorSeverity: error

actions:
  - action: serve
    log: "metrics served"

errors:
  - error: notAllowedToReadStatistics
    message: "not allowed to read statistics"
    severity: warning

```



## Overview

List of security/audit events and errors that we need to log

This file contains 19 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

