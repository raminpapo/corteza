# test.go

## File Metadata
- **Path**: `server/pkg/y7s/test.go`
- **Size**: 366 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package y7s

// y7s (YAML Utils)

import (
	"gopkg.in/yaml.v3"
)

func IsSeq(n *yaml.Node) bool {
	return n.Kind == yaml.SequenceNode
}

func IsMapping(n *yaml.Node) bool {
	return n.Kind == yaml.MappingNode
}

func IsKind(n *yaml.Node, tt ...yaml.Kind) bool {
	if n != nil {
		for _, t := range tt {
			if t == n.Kind {
				return true
			}
		}
	}

	return false
}

```



## Overview

y7s (YAML Utils)

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: IsSeq, IsMapping, IsKind

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

