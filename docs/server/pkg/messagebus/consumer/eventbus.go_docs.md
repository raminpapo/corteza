# eventbus.go

## File Metadata
- **Path**: `server/pkg/messagebus/consumer/eventbus.go`
- **Size**: 861 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package consumer

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/pkg/messagebus/types"
)

type (
	Dispatcher interface {
		Dispatch(ctx context.Context, ev eventbus.Event)
		WaitFor(ctx context.Context, ev eventbus.Event) (err error)
	}

	EventbusConsumer struct {
		queue      string
		handle     types.ConsumerType
		dispatcher Dispatcher
		servicer   types.QueueEventBuilder
	}
)

func NewEventbusConsumer(q string, servicer types.QueueEventBuilder) *EventbusConsumer {
	h := &EventbusConsumer{
		queue:      q,
		handle:     types.ConsumerEventbus,
		dispatcher: eventbus.Service(),
		servicer:   servicer,
	}

	return h
}

func (cq *EventbusConsumer) Write(ctx context.Context, p []byte) error {
	cq.dispatcher.Dispatch(ctx, cq.servicer.CreateQueueEvent(cq.queue, p))
	return nil
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: NewEventbusConsumer, Write

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

