# record.go

## File Metadata
- **Path**: `server/compose/service/event/record.go`
- **Size**: 1,173 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"strings"
	"time"
)

const (
	recordMatchValues = "record.values."
)

// Match returns false if given conditions do not match event & resource internals
func (res recordBase) Match(c eventbus.ConstraintMatcher) bool {
	return eventbus.MatchFirst(
		func() bool { return recordMatch(res.record, c) },
		func() bool { return moduleMatch(res.module, c) },
		func() bool { return namespaceMatch(res.namespace, c) },
	)
}

func recordMatch(r *types.Record, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "record.updatedAt", "record.updated-at":
		return c.Match(r.UpdatedAt.Format(time.RFC3339))
	case "record.createdAt", "record.created-at":
		return c.Match(r.CreatedAt.Format(time.RFC3339))
	case "record.deletedAt", "record.deleted-at":
		return c.Match(r.DeletedAt.Format(time.RFC3339))
	}

	if strings.HasPrefix(c.Name(), recordMatchValues) {
		fieldName := c.Name()[len(recordMatchValues):]
		for _, v := range r.Values.FilterByName(fieldName) {
			if c.Match(v.Value) {
				return true
			}
		}
	}

	return false
}

```



## Overview

This is a go file.

This file contains 43 lines of go code.

## Detailed Analysis

**Functions**: Match, recordMatch

## Related Files

- Test: [record_test.go](./record_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

