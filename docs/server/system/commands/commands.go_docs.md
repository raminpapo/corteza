# commands.go

## File Metadata
- **Path**: `server/system/commands/commands.go`
- **Size**: 623 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package commands

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/cli"
	"github.com/spf13/cobra"
)

type (
	serviceInitializer interface {
		InitServices(ctx context.Context) error
		Activate(ctx context.Context) error
	}
)

func commandPreRunInitService(app serviceInitializer) func(*cobra.Command, []string) error {
	return func(_ *cobra.Command, _ []string) error {
		return app.InitServices(cli.Context())
	}
}

func commandPreRunInitActivate(app serviceInitializer) func(*cobra.Command, []string) error {
	return func(_ *cobra.Command, _ []string) error {
		return app.Activate(cli.Context())
	}
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: commandPreRunInitService, commandPreRunInitActivate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

