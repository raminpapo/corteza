# null.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/backoff/v2/null.go`
- **Size**: 967 bytes
- **Language**: go
- **Lines**: 51

## Source Code

```go
package backoff

import (
	"context"
	"sync"
)

// NullPolicy does not do any backoff. It allows the caller
// to execute the desired code once, and no more
type NullPolicy struct{}

func NewNull() *NullPolicy {
	return &NullPolicy{}
}

func (p *NullPolicy) Start(ctx context.Context) Controller {
	return newNullController(ctx)
}

type nullController struct {
	mu   *sync.RWMutex
	ctx  context.Context
	next chan struct{}
}

func newNullController(ctx context.Context) *nullController {
	cctx, cancel := context.WithCancel(ctx)
	c := &nullController{
		mu:   &sync.RWMutex{},
		ctx:  cctx,
		next: make(chan struct{}), // NO BUFFER
	}
	go func(ch chan struct{}, cancel func()) {
		ch <- struct{}{}
		close(ch)
		cancel()
	}(c.next, cancel)
	return c
}

func (c *nullController) Done() <-chan struct{} {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.ctx.Done()
}

func (c *nullController) Next() <-chan struct{} {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.next
}

```



## Overview

This is a go file.

This file contains 51 lines of go code.

## Detailed Analysis

**Types**: NullPolicy, nullController

**Functions**: NewNull, Start, newNullController, Done, Next

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

