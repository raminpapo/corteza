# runner.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/dal/runner.go`
- **Size**: 521 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package dal

import (
	"context"
)

type (
	tester interface {
		// Test returns a boolean output based on the expression, mostly used for filters
		// @todo remove the error and rely on validator so make sure everything is valid
		Test(ctx context.Context, params any) (bool, error)
	}

	evaluator interface {
		// Eval returns some value based on the expression, mostly used for attribute eval
		// @todo remove the error and rely on validator so make sure eve
		Eval(ctx context.Context, params any) (any, error)
	}
)

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

