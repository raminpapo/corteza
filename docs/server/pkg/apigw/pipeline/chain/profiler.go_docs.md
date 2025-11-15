# profiler.go

## File Metadata
- **Path**: `server/pkg/apigw/pipeline/chain/profiler.go`
- **Size**: 627 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package chain

import (
	"net/http"

	"github.com/cortezaproject/corteza/server/pkg/apigw/profiler"
)

type (
	chiHandlerChainProfiler struct {
		chain middleware
	}
)

func NewProfiler() *chiHandlerChainProfiler {
	return &chiHandlerChainProfiler{}
}

func (cc *chiHandlerChainProfiler) Chain(m middleware) {
	cc.chain = m
}

func (cc *chiHandlerChainProfiler) Handler() http.Handler {
	// wrap handlers around the chain so we get some profiling info
	cc.chain = append([]func(http.Handler) http.Handler{profiler.StartHandler}, cc.chain...)
	cc.chain = append(cc.chain, profiler.FinishHandler)

	return chiHandler(cc.chain)
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: NewProfiler, Chain, Handler

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

