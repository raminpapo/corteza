# store_interface.go

## File Metadata
- **Path**: `server/pkg/rbac/store_interface.go`
- **Size**: 328 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package rbac

import (
	"context"
)

type (
	// All
	rbacRulesStore interface {
		SearchRbacRules(ctx context.Context, f RuleFilter) (RuleSet, RuleFilter, error)
		UpsertRbacRule(ctx context.Context, rr ...*Rule) error
		DeleteRbacRule(ctx context.Context, rr ...*Rule) error
		TruncateRbacRules(ctx context.Context) error
	}
)

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

