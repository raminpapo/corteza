# type.go

## File Metadata
- **Path**: `server/automation/rest/type.go`
- **Size**: 515 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package rest

import (
	"context"
	"github.com/cortezaproject/corteza/server/automation/rest/request"
	"github.com/cortezaproject/corteza/server/automation/service"
)

type (
	Type struct {
		reg interface {
			Types() []string
		}
	}

	typeSetPayload struct {
		Set []string `json:"set"`
	}
)

func (Type) New() *Type {
	ctrl := &Type{reg: service.Registry()}
	return ctrl
}

func (ctrl Type) List(_ context.Context, _ *request.TypeList) (interface{}, error) {
	return typeSetPayload{Set: ctrl.reg.Types()}, nil
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: New, List

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

