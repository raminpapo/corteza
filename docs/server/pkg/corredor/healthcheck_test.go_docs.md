# healthcheck_test.go

## File Metadata
- **Path**: `server/pkg/corredor/healthcheck_test.go`
- **Size**: 328 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package corredor

import (
	"context"
	"testing"

	"github.com/cortezaproject/corteza/server/pkg/options"
	"go.uber.org/zap"
)

// tested with
// go test -count 10 -race -run TestDataRace ./pkg/corredor/...
func TestDataRace(t *testing.T) {
	go Setup(zap.NewNop(), options.CorredorOpt{})
	go Healthcheck(context.Background())
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: TestDataRace

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

