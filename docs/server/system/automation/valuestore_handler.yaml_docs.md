# valuestore_handler.yaml

## File Metadata
- **Path**: `server/system/automation/valuestore_handler.yaml`
- **Size**: 396 bytes
- **Language**: yaml
- **Lines**: 20

## Source Code

```yaml
snippets:

labels: &labels
  templates:  "step,workflow"

functions:
  env:
    meta:
      short: Get ENV variable
      description: Get ENV variable for the specified key. If the key doesn't correspond to any value, nil is returned
    params:
      key: 
        required: true
        types:
          - { wf: String }
    labels:
      <<: *labels
    results:
      value:
        wf: Any

```



## Overview

This is a yaml file.

This file contains 20 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

