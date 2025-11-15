# 1500_record_settings.yaml

## File Metadata
- **Path**: `server/provision/701_service-solution/1500_record_settings.yaml`
- **Size**: 289 bytes
- **Language**: yaml
- **Lines**: 13

## Source Code

```yaml
namespace: service-solution
records:
  Department:
  - (envoy): { skipIf: "!missing" }
    values:
      Name: "Service"
      HourCost: "50"
  Settings:
  - (envoy): { skipIf: "!missing" }
    values:
      KBNextNumber: "1"
      DefaultCostPerHour: "50"
      DefaultTimeUpdate: "0.25"

```



## Overview

This is a yaml file.

This file contains 13 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

