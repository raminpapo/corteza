# function.go

## File Metadata
- **Path**: `server/automation/rest/function.go`
- **Size**: 634 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package rest

import (
	"context"
	"github.com/cortezaproject/corteza/server/automation/rest/request"
	"github.com/cortezaproject/corteza/server/automation/service"
	"github.com/cortezaproject/corteza/server/automation/types"
)

type (
	Function struct {
		reg interface {
			Functions() []*types.Function
		}
	}

	functionSetPayload struct {
		Set []*types.Function `json:"set"`
	}
)

func (Function) New() *Function {
	ctrl := &Function{reg: service.Registry()}
	return ctrl
}

func (ctrl Function) List(_ context.Context, _ *request.FunctionList) (interface{}, error) {
	return functionSetPayload{Set: ctrl.reg.Functions()}, nil
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: New, List

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

