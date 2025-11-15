# apigw_body_handler.go

## File Metadata
- **Path**: `server/automation/automation/apigw_body_handler.go`
- **Size**: 513 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package automation

import (
	"context"
	"io"
)

type (
	apigwBodyHandler struct {
		reg apigwBodyHandlerRegistry
	}
)

func ApigwBodyHandler(reg queueHandlerRegistry) *apigwBodyHandler {
	h := &apigwBodyHandler{
		reg: reg,
	}

	h.register()
	return h
}

func (h apigwBodyHandler) read(ctx context.Context, args *apigwBodyReadArgs) (res *apigwBodyReadResults, err error) {
	res = &apigwBodyReadResults{}

	bb, err := io.ReadAll(args.Request.Body)

	if err != nil {
		return
	}

	res.Body = string(bb)

	return
}

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Functions**: ApigwBodyHandler, read

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

