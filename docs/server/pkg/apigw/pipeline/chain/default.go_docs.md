# default.go

## File Metadata
- **Path**: `server/pkg/apigw/pipeline/chain/default.go`
- **Size**: 641 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package chain

import (
	"net/http"

	"github.com/go-chi/chi/v5"
)

type (
	middleware []func(http.Handler) http.Handler

	ChainHandler interface {
		Handler() http.Handler
		Chain(middleware)
	}

	chiHandlerChainDefault struct {
		chain middleware
	}
)

func NewDefault() *chiHandlerChainDefault {
	return &chiHandlerChainDefault{}
}

func (cc *chiHandlerChainDefault) Chain(m middleware) {
	cc.chain = m
}

func (cc *chiHandlerChainDefault) Handler() http.Handler {
	return chiHandler(cc.chain)
}

func chiHandler(cc middleware) http.Handler {
	return chi.
		Chain(cc...).
		HandlerFunc(func(rw http.ResponseWriter, r *http.Request) {})
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: NewDefault, Chain, Handler, chiHandler

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

