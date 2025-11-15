# loop_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/loop_handler.yaml`
- **Size**: 1,293 bytes
- **Language**: yaml
- **Lines**: 62

## Source Code

```yaml
name: loop

imports:
  - io

functions:
  sequence:
    kind: iterator
    meta:
      short: Iterates over sequence of numbers
    params:
      first: { types: [ { wf: Integer } ] }
      last:  { types: [ { wf: Integer } ] }
      step:  { types: [ { wf: Integer } ] }
    results:
      counter:
        wf: Integer
      isFirst:
        wf: Boolean
      isLast:
        wf: Boolean

  do:
    kind: iterator
    meta:
      short: Condition
      description: Iterates while condition is true
    params:
      while:
        required: true
        types: [ { wf: String } ]
        meta:
          label: Expression tested before each iteration
          description: Expression to be evaluated each iteration; loop will continue until expression is true

  each:
    kind: iterator
    meta:
      short: Items
      description: Iterates over set of items
    params:
      items:
        required: true
        types: [ { wf: Array } ]
    results:
      item:
        wf: Any
        go: 'interface{}'

  lines:
    kind: iterator
    meta:
      short: Stream lines
      description: Iterates over lines from stream
    params:
      stream:
        required: true
        types: [ { wf: Reader, go: "io.Reader" } ]
    results:
      line:
        wf: String
        go: string

```



## Overview

This is a yaml file.

This file contains 62 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

