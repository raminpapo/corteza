# sync_structure.go

## File Metadata
- **Path**: `server/federation/commands/sync_structure.go`
- **Size**: 753 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package commands

import (
	"context"

	cs "github.com/cortezaproject/corteza/server/compose/service"
	"github.com/cortezaproject/corteza/server/federation/service"
	ss "github.com/cortezaproject/corteza/server/system/service"
	"github.com/spf13/cobra"
)

func commandSyncStructure(ctx context.Context) func(*cobra.Command, []string) {
	return func(_ *cobra.Command, _ []string) {
		syncService := service.NewSync(
			&service.Syncer{},
			&service.Mapper{},
			service.DefaultSharedModule,
			cs.DefaultRecord,
			ss.DefaultUser,
			ss.DefaultRole)

		syncStructure := service.WorkerStructure(syncService, service.DefaultLogger)
		syncStructure.Watch(ctx, service.DefaultOptions.StructureMonitorInterval, service.DefaultOptions.StructurePageSize)
	}
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: commandSyncStructure

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

