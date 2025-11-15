# compose_page_test.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/compose_page_test.go`
- **Size**: 1,021 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package yaml

import (
	"testing"

	"github.com/stretchr/testify/require"
	"gopkg.in/yaml.v3"
)

func TestComposePage_UnmarshalYAML(t *testing.T) {
	var (
		parseString = func(src string) (*composePage, error) {
			w := &composePage{}
			return w, yaml.Unmarshal([]byte(src), w)
		}
	)

	t.Run("empty", func(t *testing.T) {
		req := require.New(t)

		w, err := parseString(``)
		req.NoError(err)
		req.NotNil(w)
		req.Nil(w.res)
	})

	t.Run("simple name", func(t *testing.T) {
		req := require.New(t)

		w, err := parseString(`{ title: Test }`)
		req.NoError(err)
		req.NotNil(w)
		req.NotNil(w.res)
		req.NotEmpty(w.res.Title)
	})

	t.Run("doc 1", func(t *testing.T) {
		req := require.New(t)

		doc, err := parseDocument("compose_page_1")
		req.NoError(err)
		req.NotNil(doc)
		req.NotNil(doc.compose)
		req.Len(doc.compose.Pages, 1)
		req.Len(doc.compose.Pages[0].children, 1)
		req.Equal(3, len(doc.compose.Pages[0].res.Blocks))
		req.NotNil(doc.compose.Pages[0].rbac)
		req.NotEmpty(doc.compose.Pages[0].rbac)
	})
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: TestComposePage_UnmarshalYAML

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

