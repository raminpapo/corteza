# queue_handler.go

## File Metadata
- **Path**: `server/automation/automation/queue_handler.go`
- **Size**: 677 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package automation

import (
	"context"
	"fmt"

	"github.com/cortezaproject/corteza/server/pkg/messagebus"
)

type (
	queueHandler struct {
		reg queueHandlerRegistry
	}
)

func QueueHandler(reg queueHandlerRegistry) *queueHandler {
	h := &queueHandler{
		reg: reg,
	}

	h.register()
	return h
}

func (h queueHandler) write(ctx context.Context, args *queueWriteArgs) (err error) {
	if !args.hasQueue {
		return fmt.Errorf("could not send message to queue, queue missing")
	}

	if !args.hasPayload {
		return fmt.Errorf("could not send message to queue, payload missing")
	}

	go func() {
		messagebus.Service().Push(args.Queue, []byte(args.payloadString))
	}()

	return nil
}

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: QueueHandler, write

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

