# compose_record_1.yaml

## File Metadata
- **Path**: `server/pkg/envoy/yaml/testdata/compose_record_1.yaml`
- **Size**: 466 bytes
- **Language**: yaml
- **Lines**: 18

## Source Code

```yaml
namespace: service-solution
records:
  Department:
  - values:
      Name: "Service"
      HourCost: "50"
  EmailTemplate:
  - values:
      Name: "Case Update"
      Description: "This is the default case update template"
      Subject: "Case: [{{Case.Number}}] {{Case.Subject}}"
      Body: |-
        <p><strong>Dear {{Contact.FirstName}}</strong></p>
  Settings:
  - values:
      KBNextNumber: "1"
      DefaultCostPerHour: "50"
      DefaultTimeUpdate: "0.25"

```



## Overview

This is a yaml file.

This file contains 18 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

