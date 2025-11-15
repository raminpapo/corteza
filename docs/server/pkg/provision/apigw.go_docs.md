# apigw.go

## File Metadata
- **Path**: `server/pkg/provision/apigw.go`
- **Size**: 921 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package provision

import (
	"context"
	"fmt"
	"net/http"

	atypes "github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/store"
	"github.com/cortezaproject/corteza/server/system/types"
	"go.uber.org/zap"
)

func apigwFilters(ctx context.Context, log *zap.Logger, s store.Storer) (err error) {
	var (
		filters types.ApigwFilterSet
	)

	if filters, _, err = store.SearchApigwFilters(ctx, s, types.ApigwFilterFilter{Ref: "jsonResponse"}); err != nil {
		return
	}

	for _, f := range filters {
		h := http.Header{}
		h.Add("Content-Type", "application/json")

		f.Ref = "response"
		f.Params = map[string]interface{}{
			"header": h,
			"input":  &atypes.Expr{Expr: f.Params["input"].(string), Type: "String"},
		}

		if err = store.UpdateApigwFilter(ctx, s, f); err != nil {
			log.Warn(fmt.Sprintf("could not migrate jsonResponse to response: %s", err))
		}
	}

	return
}

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: apigwFilters

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

