# producer.go

## File Metadata
- **Path**: `server/pkg/messagebus/types/producer.go`
- **Size**: 336 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package types

import (
	"context"
	"time"
)

type (
	Producer interface {
		Reader
		Subscriber
		Poller
	}

	Subscriber interface {
		Subscribe(ctx context.Context) <-chan interface{}
	}

	Poller interface {
		Poll(ctx context.Context) <-chan time.Time
	}

	Reader interface {
		Read(ctx context.Context) ([]QueueMessage, error)
	}
)

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

