# interface.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/backoff/v2/interface.go`
- **Size**: 534 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package backoff

import (
	"context"
	"time"

	"github.com/lestrrat-go/option"
)

type Option = option.Interface

type Controller interface {
	Done() <-chan struct{}
	Next() <-chan struct{}
}

type IntervalGenerator interface {
	Next() time.Duration
}

// Policy is an interface for the backoff policies that this package
// implements. Users must create a controller object from this
// policy to actually do anything with it
type Policy interface {
	Start(context.Context) Controller
}

type Random interface {
	Float64() float64
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Types**: Option, Controller, IntervalGenerator, Policy, Random

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

