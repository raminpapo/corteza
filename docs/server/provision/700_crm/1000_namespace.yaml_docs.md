# 1000_namespace.yaml

## File Metadata
- **Path**: `server/provision/700_crm/1000_namespace.yaml`
- **Size**: 200 bytes
- **Language**: yaml
- **Lines**: 12

## Source Code

```yaml
namespaces:
  crm:
    (envoy): { onExisting: "skip" }
    name: CRM
    enabled: true
    allow:
      authenticated:
      - module.create
      - read
    deny:
      authenticated:
      - delete

```



## Overview

This is a yaml file.

This file contains 12 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

