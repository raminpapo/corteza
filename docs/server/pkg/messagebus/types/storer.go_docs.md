# storer.go

## File Metadata
- **Path**: `server/pkg/messagebus/types/storer.go`
- **Size**: 485 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package types

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

type (
	QueueStorer interface {
		SearchQueues(context.Context, QueueFilter) ([]QueueDb, QueueFilter, error)
		CreateQueueMessage(context.Context, QueueMessage) error
		ProcessQueueMessage(context.Context, uint64, QueueMessage) error
	}

	QueueEventBuilder interface {
		CreateQueueEvent(string, []byte) eventbus.Event
	}

	QueueServicer interface {
		QueueStorer
		QueueEventBuilder
	}
)

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

