# report_test.go

## File Metadata
- **Path**: `server/system/types/report_test.go`
- **Size**: 1,283 bytes
- **Language**: go
- **Lines**: 69

## Source Code

```go
package types

import (
	"encoding/json"
	"testing"

	"github.com/stretchr/testify/require"
)

func TestQLWrapParsing(t *testing.T) {
	tcc := []struct {
		name string
		in   string
		out  string
		err  bool
	}{
		{
			name: "ast node valid",
			in:   `{"ref": "or", "args": [{"value": {"@type": "String","@value": "Maria"}}, {"value": {"@type": "String","@value": "Maria"}}]}`,
			out:  `or("Maria", "Maria")`,
		},
		{
			name: "ast raw expr valid",
			in:   `{"raw": "a || b"}`,
			out:  `or(a, b)`,
		},
		{
			name: "raw expr valid",
			in:   `"c || d"`,
			out:  `or(c, d)`,
		},
		{
			name: "ast node fnc valid",
			in:   `{"ref": "year", "args": [{"ref": "now"}]}`,
			out:  `year(now())`,
		},
		{
			name: "expr fnc valid",
			in:   `"year(now())"`,
			out:  `year(now())`,
		},
		{
			name: "raw expr empty",
			in:   `""`,
			// this is what Stringer returns
			out: `<nil>`,
		},
		{
			name: "ast node empty",
			in:   `{}`,
			// this is what Stringer returns
			out: `<nil>`,
		},
	}

	for _, tc := range tcc {
		t.Run(tc.name, func(t *testing.T) {
			w := &ReportFilterExpr{}

			err := json.Unmarshal([]byte(tc.in), &w)
			if tc.err {
				require.Error(t, err)
			} else {
				require.NoError(t, err)
				require.Equal(t, tc.out, w.ASTNode.String())
			}
		})
	}
}

```



## Overview

This is a go file.

This file contains 69 lines of go code.

## Detailed Analysis

**Functions**: TestQLWrapParsing

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

