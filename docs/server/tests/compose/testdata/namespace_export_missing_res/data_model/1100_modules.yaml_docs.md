# 1100_modules.yaml

## File Metadata
- **Path**: `server/tests/compose/testdata/namespace_export_missing_res/data_model/1100_modules.yaml`
- **Size**: 725 bytes
- **Language**: yaml
- **Lines**: 42

## Source Code

```yaml
namespace: ns1
modules:
  mod1:
    name: mod1 name
    fields:
      f1:
        label: f1 label
        kind: String
        required: true
      f2:
        label: f2 label
        kind: Select
        options:
          options:
          - f2 opt 1
          - f2 opt 2
          - f2 opt 3
      f3:
        label: f3 label
        kind: Record
        options:
          labelField: f_label
          module: mod2
          queryFields:
          - f1

  mod2:
    name: mod2 name
    fields:
      f_label:
        label: f_label record label
      f1:
        label: f1 label
        kind: String
        required: true

  mod3:
    name: mod3 name
    fields:
      f1:
        label: f1 label
        kind: String

```



## Overview

This is a yaml file.

This file contains 42 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

