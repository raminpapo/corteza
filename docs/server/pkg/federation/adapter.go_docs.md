# adapter.go

## File Metadata
- **Path**: `server/pkg/federation/adapter.go`
- **Size**: 300 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package federation

import (
	"io"

	"github.com/cortezaproject/corteza/server/pkg/options"
)

type (
	EncoderAdapter interface {
		BuildStructure(io.Writer, options.FederationOpt, interface{}) (interface{}, error)
		BuildData(io.Writer, options.FederationOpt, interface{}) (interface{}, error)
	}
)

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

