# sync_data.go

## File Metadata
- **Path**: `server/federation/commands/sync_data.go`
- **Size**: 723 bytes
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

func commandSyncData(ctx context.Context) func(*cobra.Command, []string) {
	return func(_ *cobra.Command, _ []string) {
		syncService := service.NewSync(
			&service.Syncer{},
			&service.Mapper{},
			service.DefaultSharedModule,
			cs.DefaultRecord,
			ss.DefaultUser,
			ss.DefaultRole)

		syncData := service.WorkerData(syncService, service.DefaultLogger)
		syncData.Watch(ctx, service.DefaultOptions.DataMonitorInterval, service.DefaultOptions.DataPageSize)
	}
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: commandSyncData

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

