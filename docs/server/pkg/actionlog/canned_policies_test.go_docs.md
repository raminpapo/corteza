# canned_policies_test.go

## File Metadata
- **Path**: `server/pkg/actionlog/canned_policies_test.go`
- **Size**: 868 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package actionlog

import (
	"testing"
)

func TestCannedPolies(t *testing.T) {
	tests := []struct {
		name string
		actn *Action
		mtch policyMatcher
		want bool
	}{
		{
			"debug policy should pass on anything",
			&Action{},
			MakeDebugPolicy(),
			true,
		},
		{
			"production policy should record notice",
			&Action{Severity: Notice},
			MakeProductionPolicy(),
			true,
		},
		{
			"production policy should not record debug",
			&Action{Severity: Debug},
			MakeProductionPolicy(),
			false,
		},
		{
			"disabled policy should not record anything",
			&Action{Severity: Alert},
			MakeDisabledPolicy(),
			false,
		},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if tt.want != tt.mtch.Match(tt.actn) {
				if tt.want {
					t.Errorf("expecting to match")
				} else {
					t.Errorf("expecting not to match ")
				}
			}
		})
	}
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: TestCannedPolies

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

