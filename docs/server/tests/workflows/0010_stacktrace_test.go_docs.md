# 0010_stacktrace_test.go

## File Metadata
- **Path**: `server/tests/workflows/0010_stacktrace_test.go`
- **Size**: 963 bytes
- **Language**: go
- **Lines**: 52

## Source Code

```go
package workflows

import (
	"testing"
)

func Test0010_stacktrace(t *testing.T) {
	t.Skip("@todo envoy not yet refactored")

	// var (
	// 	ctx = bypassRBAC(context.Background())
	// 	req = require.New(t)
	// )

	// req.NoError(truncateRecords(ctx))
	// req.NoError(defStore.TruncateComposeModules(ctx))
	// req.NoError(defStore.TruncateComposeNamespaces(ctx))

	// loadScenario(ctx, t)

	// for rep := 0; rep < 11; rep++ {
	// 	t.Run(fmt.Sprintf("iteration %d", rep), func(t *testing.T) {
	// 		var (
	// 			_, trace = mustExecWorkflow(ctx, t, "testing", autTypes.WorkflowExecParams{})
	// 		)

	// 		// 6x iterator, 5x continue, 1x terminator, 1x completed
	// 		req.Len(trace, 13)

	// 		steps := []uint64{
	// 			10,
	// 			11,
	// 			10,
	// 			11,
	// 			10,
	// 			11,
	// 			10,
	// 			11,
	// 			10,
	// 			11,

	// 			10,
	// 			12,
	// 			0,
	// 		}

	// 		for i := 0; i < 13; i++ {
	// 			req.Equal(steps[i], trace[i].StepID)
	// 		}
	// 	})
	// }
}

```



## Overview

This is a go file.

This file contains 52 lines of go code.

## Detailed Analysis

**Functions**: Test0010_stacktrace

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

