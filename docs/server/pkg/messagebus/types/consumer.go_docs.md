# consumer.go

## File Metadata
- **Path**: `server/pkg/messagebus/types/consumer.go`
- **Size**: 500 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package types

import (
	"context"
)

const (
	ConsumerCorteza  ConsumerType = "corteza"
	ConsumerNoop     ConsumerType = "noop"
	ConsumerRedis    ConsumerType = "redis"
	ConsumerStore    ConsumerType = "store"
	ConsumerEventbus ConsumerType = "eventbus"
)

type (
	ConsumerType string

	Consumer interface {
		Write(ctx context.Context, p []byte) error
	}
)

func ConsumerTypes() []ConsumerType {
	return []ConsumerType{
		ConsumerCorteza,
		ConsumerEventbus,
		ConsumerRedis,
		ConsumerStore,
	}
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: ConsumerTypes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

