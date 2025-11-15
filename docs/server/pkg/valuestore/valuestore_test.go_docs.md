# valuestore_test.go

## File Metadata
- **Path**: `server/pkg/valuestore/valuestore_test.go`
- **Size**: 593 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package valuestore

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func TestSettingEnv(t *testing.T) {
	s := New()
	s.SetEnv(map[string]any{
		"k1": "v1",
		"k2": "v2",
	})

	require.Equal(t, "v1", s.Env("k1"))
	require.Equal(t, "v2", s.Env("k2"))
}

func TestPreventResettingEnv(t *testing.T) {
	s := New()
	s.SetEnv(map[string]any{
		"k1": "v1",
		"k2": "v2",
	})

	require.Panics(t, func() {
		s.SetEnv(map[string]any{
			"k3": "v3",
			"k4": "v4",
		})
	})
}

func TestPreventUninitializedAccess(t *testing.T) {
	s := New()

	require.Panics(t, func() {
		s.Env("k1")
	})
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: TestSettingEnv, TestPreventResettingEnv, TestPreventUninitializedAccess

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

