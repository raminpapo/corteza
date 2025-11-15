# handle.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/handle/handle.go`
- **Size**: 781 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package handle

import (
	"regexp"
	"strings"
)

var (
	validHandle  = regexp.MustCompile(`^[A-Za-z][0-9A-Za-z_\-.]*[A-Za-z0-9]$`)
	invalidChars = regexp.MustCompile(`[^0-9A-Za-z_\-.]+`)
)

func IsValid(s string) bool {
	return s == "" || (len(s) >= 2 && validHandle.MatchString(s))
}

// Cast transforms candidates to find a valid (non-empty) handle
func Cast(check func(string) bool, candidates ...string) (handle string, ok bool) {
	ok = true

	for _, c := range candidates {
		if c == "" {
			continue
		}

		// Capitalize
		handle = strings.ReplaceAll(c[:1]+strings.Title(c)[1:], " ", "")
		handle = invalidChars.ReplaceAllString(handle, "")

		if handle == "" {
			continue
		}

		if IsValid(handle) && (check == nil || check(handle)) {
			return
		}
	}

	return "", false
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: IsValid, Cast

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

