# step.go

## File Metadata
- **Path**: `server/pkg/wfexec/step.go`
- **Size**: 638 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package wfexec

import (
	"context"
)

type (
	Steps []Step
	Step  interface {
		ID() uint64
		SetID(uint64)
		Exec(context.Context, *ExecRequest) (ExecResponse, error)
	}

	StepIdentifier struct{ id uint64 }

	execFn func(context.Context, *ExecRequest) (ExecResponse, error)

	genericStep struct {
		StepIdentifier
		fn execFn
	}
)

func (i *StepIdentifier) ID() uint64      { return i.id }
func (i *StepIdentifier) SetID(id uint64) { i.id = id }

func NewGenericStep(fn execFn) *genericStep {
	return &genericStep{fn: fn}
}

func (g *genericStep) Exec(ctx context.Context, r *ExecRequest) (ExecResponse, error) {
	return g.fn(ctx, r)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: ID, SetID, NewGenericStep, Exec

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

