# yaml_encode.go

## File Metadata
- **Path**: `server/automation/envoy/yaml_encode.go`
- **Size**: 297 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package envoy

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/envoyx"
	"gopkg.in/yaml.v3"
)

func (e YamlEncoder) encode(ctx context.Context, base *yaml.Node, p envoyx.EncodeParams, rt string, nodes envoyx.NodeSet, tt envoyx.Traverser) (out *yaml.Node, err error) {
	return
}

```



## Overview

This is a go file.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: encode

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

