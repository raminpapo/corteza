# main.go

## File Metadata
- **Path**: `server/cmd/corteza/main.go`
- **Size**: 297 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package main

import (
	"github.com/cortezaproject/corteza/server/app"
	"github.com/cortezaproject/corteza/server/pkg/cli"
	"github.com/cortezaproject/corteza/server/pkg/logger"
)

func main() {
	// Initialize logger before any other action
	logger.Init()

	cli.HandleError(app.New().Execute())
}

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: main

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

