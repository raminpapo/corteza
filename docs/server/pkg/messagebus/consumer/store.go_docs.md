# store.go

## File Metadata
- **Path**: `server/pkg/messagebus/consumer/store.go`
- **Size**: 778 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package consumer

import (
	"context"
	"time"

	"github.com/cortezaproject/corteza/server/pkg/messagebus/store"
	"github.com/cortezaproject/corteza/server/pkg/messagebus/types"
)

type (
	StoreConsumer struct {
		queue  string
		handle types.ConsumerType
		client store.StoreClient
		poll   *time.Ticker
	}
)

func NewStoreConsumer(q string, s types.QueueServicer) *StoreConsumer {
	h := &StoreConsumer{
		queue:  q,
		handle: types.ConsumerStore,
		client: store.NewClient(s),
	}

	return h
}

func (cq *StoreConsumer) Write(ctx context.Context, p []byte) error {
	return cq.client.Add(ctx, cq.queue, p)
}

func (cq *StoreConsumer) SetStore(s types.QueueStorer) {
	cq.client.SetStore(s)
}

func (cq *StoreConsumer) GetStore() types.QueueStorer {
	return cq.client.GetStore()
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: NewStoreConsumer, Write, SetStore, GetStore

## Related Files

- Test: [store_test.go](./store_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

