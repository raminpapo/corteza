# queue_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/queue_handler.yaml`
- **Size**: 313 bytes
- **Language**: yaml
- **Lines**: 18

## Source Code

```yaml
imports:
  - io

functions:
  write:
    meta:
      short: Queue message send
    params:
      payload:
        required: true
        types:
          - { wf: String,   suffix: String }
          - { wf: Reader,   suffix: Stream }
      queue:
        required: true
        types:
          - { wf: String }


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

