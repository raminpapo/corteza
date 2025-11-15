# error_handler.go

## File Metadata
- **Path**: `server/automation/types/error_handler.go`
- **Size**: 568 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package types

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/expr"
	"github.com/cortezaproject/corteza/server/pkg/wfexec"
)

type (
	errorHandlerStep struct {
		wfexec.StepIdentifier
		handler wfexec.Step
		results *expr.Vars
	}
)

func ErrorHandlerStep(h wfexec.Step, rr *expr.Vars) *errorHandlerStep {
	return &errorHandlerStep{handler: h, results: rr}
}

// Exec errorHandler step
func (h errorHandlerStep) Exec(ctx context.Context, r *wfexec.ExecRequest) (wfexec.ExecResponse, error) {
	return wfexec.ErrorHandler(h.handler, h.results), nil
}

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: ErrorHandlerStep, Exec

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

