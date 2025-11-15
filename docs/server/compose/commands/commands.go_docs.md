# commands.go

## File Metadata
- **Path**: `server/compose/commands/commands.go`
- **Size**: 361 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package commands

import (
	"context"
	"github.com/spf13/cobra"
)

type (
	serviceInitializer interface {
		InitServices(ctx context.Context) error
	}
)

func Base(ctx context.Context, app serviceInitializer) (cmd *cobra.Command) {
	cmd = &cobra.Command{
		Use:     "compose",
		Aliases: []string{"cmp"},
	}

	cmd.AddCommand(
		Records(ctx, app),
	)

	return
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: Base

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

