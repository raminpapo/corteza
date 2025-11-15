# document_test.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/document_test.go`
- **Size**: 322 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package yaml

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func TestDocument_UnmarshalYAML(t *testing.T) {
	t.Run("doc 1", func(t *testing.T) {
		req := require.New(t)
		doc, err := parseDocument("global_rbac_1")
		req.NoError(err)
		req.NotNil(doc)
		req.NotNil(doc.rbac)
		req.NotEmpty(doc.rbac)
	})
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: TestDocument_UnmarshalYAML

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

