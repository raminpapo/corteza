# compose_module_rbac.yaml

## File Metadata
- **Path**: `server/pkg/envoy/yaml/testdata/compose_module_rbac.yaml`
- **Size**: 144 bytes
- **Language**: yaml
- **Lines**: 10

## Source Code

```yaml
namespace: crm
modules:
  Account:
    name: Account
    allow:
      authenticated:
      - read
    deny:
      authenticated:
      - delete

```



## Overview

This is a yaml file.

This file contains 10 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

