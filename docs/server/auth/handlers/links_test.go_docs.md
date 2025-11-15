# links_test.go

## File Metadata
- **Path**: `server/auth/handlers/links_test.go`
- **Size**: 679 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package handlers

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func Test_sanitizeLink(t *testing.T) {
	type (
		tt struct {
			name   string
			link   string
			expect string
		}
	)

	tcc := []tt{
		{
			name:   `empty link`,
			link:   ``,
			expect: `//`,
		},
		{
			name:   `Example URL with query`,
			link:   `https://example.url/query`,
			expect: `//example.url/query`,
		},
		{
			name:   `URL with additional js`,
			link:   `javascript:window.alert('foobar')`,
			expect: `//javascript:window.alert(foobar)`,
		},
	}

	for _, tc := range tcc {
		t.Run(tc.name, func(t *testing.T) {
			require.New(t).Equal(tc.expect, sanitizeLink(tc.link))
		})
	}
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: Test_sanitizeLink

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

