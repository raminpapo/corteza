# valuestore_handler.go

## File Metadata
- **Path**: `server/system/automation/valuestore_handler.go`
- **Size**: 574 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package automation

import (
	"context"
)

type (
	envGetter interface {
		Env(k string) (v any)
	}

	valuestoreHandler struct {
		reg    valuestoreHandlerRegistry
		getter envGetter
	}
)

func ValuestoreHandler(reg valuestoreHandlerRegistry, getter envGetter) *valuestoreHandler {
	h := &valuestoreHandler{
		reg:    reg,
		getter: getter,
	}

	h.register()
	return h
}

func (h valuestoreHandler) env(ctx context.Context, args *valuestoreEnvArgs) (results *valuestoreEnvResults, err error) {
	results = &valuestoreEnvResults{
		Value: h.getter.Env(args.Key),
	}
	return
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: ValuestoreHandler, env

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

