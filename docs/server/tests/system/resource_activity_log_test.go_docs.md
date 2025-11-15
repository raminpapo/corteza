# resource_activity_log_test.go

## File Metadata
- **Path**: `server/tests/system/resource_activity_log_test.go`
- **Size**: 872 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package system

import (
	"context"
	discoveryType "github.com/cortezaproject/corteza/server/discovery/types"
	"github.com/cortezaproject/corteza/server/pkg/id"
	"github.com/cortezaproject/corteza/server/store"
	"github.com/cortezaproject/corteza/server/system/service"
	"testing"
)

func (h helper) clearActivityLog() {
	h.noError(store.TruncateResourceActivitys(context.Background(), service.DefaultStore))
}

func (h helper) repoMakeActivityLog() *discoveryType.ResourceActivity {
	var res = &discoveryType.ResourceActivity{
		ID:             id.Next(),
		ResourceID:     id.Next(),
		ResourceType:   "compose:record",
		ResourceAction: "create",
	}

	h.a.NoError(store.CreateResourceActivity(context.Background(), service.DefaultStore, res))

	return res
}

func TestCreateActivityLog(t *testing.T) {
	h := newHelper(t)
	h.clearActionLog()

	h.repoMakeActivityLog()
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: clearActivityLog, repoMakeActivityLog, TestCreateActivityLog

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

