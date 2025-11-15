# category.go

## File Metadata
- **Path**: `server/vendor/github.com/getsentry/sentry-go/internal/ratelimit/category.go`
- **Size**: 1,111 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package ratelimit

import "strings"

// Reference:
// https://github.com/getsentry/relay/blob/0424a2e017d193a93918053c90cdae9472d164bf/relay-common/src/constants.rs#L116-L127

// Category classifies supported payload types that can be ingested by Sentry
// and, therefore, rate limited.
type Category string

// Known rate limit categories. As a special case, the CategoryAll applies to
// all known payload types.
const (
	CategoryAll         Category = ""
	CategoryError       Category = "error"
	CategoryTransaction Category = "transaction"
)

// knownCategories is the set of currently known categories. Other categories
// are ignored for the purpose of rate-limiting.
var knownCategories = map[Category]struct{}{
	CategoryAll:         {},
	CategoryError:       {},
	CategoryTransaction: {},
}

// String returns the category formatted for debugging.
func (c Category) String() string {
	switch c {
	case "":
		return "CategoryAll"
	default:
		var b strings.Builder
		b.WriteString("Category")
		for _, w := range strings.Fields(string(c)) {
			b.WriteString(strings.Title(w))
		}
		return b.String()
	}
}

```



## Overview

Reference:
https://github.com/getsentry/relay/blob/0424a2e017d193a93918053c90cdae9472d164bf/relay-common/src/constants.rs#L116-L127
Category classifies supported payload types that can be ingested by Sentry
and, therefore, rate limited.

This file contains 41 lines of go code.

## Detailed Analysis

**Types**: Category

**Functions**: String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

