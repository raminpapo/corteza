# service.go

## File Metadata
- **Path**: `server/discovery/service/service.go`
- **Size**: 874 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package service

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/pkg/options"
	"github.com/cortezaproject/corteza/server/store"
	"go.uber.org/zap"
)

var (
	DefaultOption options.DiscoveryOpt

	// DefaultStore is an interface to storage backend(s)
	// ng (next-gen) is a temporary prefix
	// so that we can differentiate between it and the file-only store
	DefaultStore store.Storer

	DefaultResourceActivity *resourceActivity
)

// Initialize discovery service
func Initialize(_ context.Context, log *zap.Logger, opt options.DiscoveryOpt, s store.Storer) (err error) {
	DefaultOption = opt

	// we're doing conversion to avoid having
	// store interface exposed or generated inside app package
	DefaultStore = s

	DefaultResourceActivity = ResourceActivity(log, opt, s, eventbus.Service())

	return
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: Initialize

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

