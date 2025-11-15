# input_test.go

## File Metadata
- **Path**: `server/pkg/locale/input_test.go`
- **Size**: 855 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package locale

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func Test_SanitizeMessage(t *testing.T) {
	tests := []struct {
		name string
		in   string
		out  string
	}{
		{"simple", "abc", "abc"},
		{"accents", "čšž", "čšž"},
		{"safe html", "<b>čšž</b>", "<b>čšž</b>"},
		{"unsafe html", `<a href="javascript:document.location='https://cortezaproject.org/'">XSS</A>`, "XSS"},

		{"regular link", `<a href="https://cortezaproject.org/">home</a>`, `<a href="https://cortezaproject.org/" rel="nofollow">home</a>`},
		{"link with target", `<a href="https://cortezaproject.org/" target="_blank">home</a>`, `<a href="https://cortezaproject.org/" target="_blank" rel="nofollow noopener">home</a>`},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			require.Equal(t, tt.out, SanitizeMessage(tt.in))
		})
	}
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: Test_SanitizeMessage

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

