# expression.go

## File Metadata
- **Path**: `server/system/rest/expression.go`
- **Size**: 597 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package rest

import (
	"context"

	"github.com/cortezaproject/corteza/server/system/rest/request"
	"github.com/cortezaproject/corteza/server/system/service"
)

type (
	Expression struct {
		svc exprService
	}

	exprService interface {
		Evaluate(context.Context, map[string]string, map[string]any) (map[string]any, error)
	}
)

func (Expression) New() *Expression {
	return &Expression{
		svc: service.DefaultExpression,
	}
}

func (ctrl *Expression) Evaluate(ctx context.Context, r *request.ExpressionEvaluate) (interface{}, error) {
	return ctrl.svc.Evaluate(ctx, r.Expressions, r.Variables)
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: New, Evaluate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

