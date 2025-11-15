# store_encode.go

## File Metadata
- **Path**: `server/automation/envoy/store_encode.go`
- **Size**: 843 bytes
- **Language**: go
- **Lines**: 36

## Source Code

```go
package envoy

import (
	"context"
	"time"

	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/envoyx"
	"github.com/cortezaproject/corteza/server/store"
)

func (e StoreEncoder) encode(ctx context.Context, p envoyx.EncodeParams, s store.Storer, rt string, nn envoyx.NodeSet, tree envoyx.Traverser) (err error) {
	return
}

func (e StoreEncoder) setWorkflowDefaults(res *types.Workflow) (err error) {
	if res.CreatedAt.IsZero() {
		res.CreatedAt = time.Now()
	}
	return
}

func (e StoreEncoder) validateWorkflow(res *types.Workflow) (err error) {
	return
}

func (e StoreEncoder) setTriggerDefaults(res *types.Trigger) (err error) {
	if res.CreatedAt.IsZero() {
		res.CreatedAt = time.Now()
	}
	return
}

func (e StoreEncoder) validateTrigger(res *types.Trigger) (err error) {
	return
}

```



## Overview

This is a go file.

This file contains 36 lines of go code.

## Detailed Analysis

**Functions**: encode, setWorkflowDefaults, validateWorkflow, setTriggerDefaults, validateTrigger

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

