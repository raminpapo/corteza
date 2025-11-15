# log.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/log.go`
- **Size**: 532 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package rdbms

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/logger"
	"go.uber.org/zap"
)

// log() returns named logger with caller skip and stacktrace set to Fatal
//
// It checks the given context for logger before falling back to one set on the store
func (s Store) log(ctx context.Context) *zap.Logger {
	return logger.ContextValue(ctx, s.Logger, logger.Default(), zap.NewNop()).
		Named("store").
		WithOptions(zap.AddCallerSkip(2))
}

func (s Store) SetLogger(logger *zap.Logger) {
	s.Logger = logger
}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: log, SetLogger

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

