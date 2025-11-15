# jsenv_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/jsenv_handler.yaml`
- **Size**: 464 bytes
- **Language**: yaml
- **Lines**: 26

## Source Code

```yaml
imports:
  - io

functions:
  execute:
    meta:
      short: Process arbitrary data in jsenv
    params:
      scope:
        required: true
        types:
          - { wf: Any }
          - { wf: Reader,  suffix: Stream }
      source:
        required: true
        types:
          - { wf: String }
    results:
      resultString:
        wf: String
      resultInt:
        wf: Integer
      resultBool:
        wf: Boolean
      resultAny:
        wf: Any

```



## Overview

This is a yaml file.

This file contains 26 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

