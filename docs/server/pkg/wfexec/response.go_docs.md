# response.go

## File Metadata
- **Path**: `server/pkg/wfexec/response.go`
- **Size**: 972 bytes
- **Language**: go
- **Lines**: 54

## Source Code

```go
package wfexec

import (
	"github.com/cortezaproject/corteza/server/pkg/expr"
	"time"
)

type (
	ExecResponse interface{}
	partial      struct{}

	errHandler struct {
		handler Step
		results *expr.Vars
	}

	termination struct{}

	delayed struct {
		// when not nil, assuming delayed
		resumeAt time.Time

		// state to be resumed
		state *State
	}

	// when session is resumed from a delay we'll replace
	// delay step on state with the a generic step that will return resumed{}
	resumed struct{}
)

func Delay(until time.Time) *delayed {
	return &delayed{resumeAt: until}
}

func Resume() *resumed {
	return &resumed{}
}

func ErrorHandler(h Step, results *expr.Vars) *errHandler {
	return &errHandler{handler: h, results: results}
}

func Termination() *termination {
	return &termination{}
}

type (
	loopBreak    struct{}
	loopContinue struct{}
)

func LoopBreak() *loopBreak       { return &loopBreak{} }
func LoopContinue() *loopContinue { return &loopContinue{} }

```



## Overview

This is a go file.

This file contains 54 lines of go code.

## Detailed Analysis

**Functions**: Delay, Resume, ErrorHandler, Termination, LoopBreak, LoopContinue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

