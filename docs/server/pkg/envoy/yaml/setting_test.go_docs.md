# setting_test.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/setting_test.go`
- **Size**: 416 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package yaml

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func TestSettings_UnmarshalYAML(t *testing.T) {
	t.Run("settings 1", func(t *testing.T) {
		req := require.New(t)

		doc, err := parseDocument("settings_1")
		req.NoError(err)
		req.NotNil(doc)
		req.Len(doc.settings, 11)
		// req.Contains(doc.settings, "privacy.mask.email")
		// req.Equal(true, doc.settings["privacy.mask.email"])
	})
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: TestSettings_UnmarshalYAML

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

