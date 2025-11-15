# corredor_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/corredor_handler.yaml`
- **Size**: 379 bytes
- **Language**: yaml
- **Lines**: 15

## Source Code

```yaml
name: corredor

functions:
  exec:
    kind: function
    meta:
      short: Corredor automation script executor
      description: Executes script in Corredor Automation server
    params:
      script: { types: [ { wf: String } ], required: true }
      args:  { types: [ { wf: Vars, go: '*expr.Vars' } ] }
    results:
      results:
        wf: Vars
        go: '*expr.Vars'

```



## Overview

This is a yaml file.

This file contains 15 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

