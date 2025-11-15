# log_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/log_handler.yaml`
- **Size**: 718 bytes
- **Language**: yaml
- **Lines**: 45

## Source Code

```yaml
params:
  message: &message
    required: true
    types:
      - { wf: String }
  fields: &fields
    types:
      - { wf: KV }

labels: &labels
  debug:  "step"
  logger: "step,workflow"

functions:
  debug:
    meta:
      short: Log debug message
    labels: *labels
    params:
      message: *message
      fields: *fields

  info:
    meta:
      short: Log info message
    labels: *labels
    params:
      message: *message
      fields:  *fields

  warn:
    meta:
      short: Log warning message
    labels: *labels
    params:
      message: *message
      fields:  *fields

  error:
    meta:
      short: Log error message
    labels: *labels
    params:
      message: *message
      fields:  *fields

```



## Overview

This is a yaml file.

This file contains 45 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

