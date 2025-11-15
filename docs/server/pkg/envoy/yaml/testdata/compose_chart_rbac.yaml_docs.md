# compose_chart_rbac.yaml

## File Metadata
- **Path**: `server/pkg/envoy/yaml/testdata/compose_chart_rbac.yaml`
- **Size**: 129 bytes
- **Language**: yaml
- **Lines**: 9

## Source Code

```yaml
namespace: crm
charts:
  ChartHandle:
    allow:
      authenticated:
      - read
    deny:
      authenticated:
      - delete

```



## Overview

This is a yaml file.

This file contains 9 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

