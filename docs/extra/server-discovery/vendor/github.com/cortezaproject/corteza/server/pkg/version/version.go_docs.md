# version.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/version/version.go`
- **Size**: 331 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package version

import (
	"time"
)

var (
	// BuildTime value is set at build time and served over API and CLI
	BuildTime = time.Now().Format(time.RFC3339)

	// Version is set as LDFLAG at build time:
	// -X github.com/cortezaproject/corteza/server/pkg/version.Version=....
	// See Makefile for details
	Version = "development"
)

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

