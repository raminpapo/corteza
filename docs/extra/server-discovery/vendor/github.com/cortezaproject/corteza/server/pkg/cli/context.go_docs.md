# context.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cli/context.go`
- **Size**: 351 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package cli

import (
	"context"

	ctxwrap "github.com/SentimensRG/ctx"
	"github.com/SentimensRG/ctx/sigctx"
)

// Context is  small wrapper that returns sig-term bound context
//
// This can be used as (proper) background context that properly terminates
// all subroutines.
func Context() context.Context {
	return ctxwrap.AsContext(sigctx.New())
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: Context

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

