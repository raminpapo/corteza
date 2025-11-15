# all.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/store/tests/all.go.tpl`
- **Size**: 311 bytes
- **Language**: text
- **Lines**: 17

## Source Code

```text
package tests

{{ template "gocode/header-gentext.tpl" }}

import (
	"testing"

	"github.com/cortezaproject/corteza/server/store"
)

func testAllGenerated(t *testing.T, s store.Storer) {
{{ range .types }}
	t.Run({{ printf "%q" .ident }}, func(t *testing.T) {
		test{{ .expIdentPlural }}(t, s)
	})
{{- end }}
}

```



## Overview

This is a text file.

This file contains 17 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

