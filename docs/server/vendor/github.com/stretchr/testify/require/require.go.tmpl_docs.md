# require.go.tmpl

## File Metadata
- **Path**: `server/vendor/github.com/stretchr/testify/require/require.go.tmpl`
- **Size**: 187 bytes
- **Language**: text
- **Lines**: 6

## Source Code

```text
{{.Comment}}
func {{.DocInfo.Name}}(t TestingT, {{.Params}}) {
	if h, ok := t.(tHelper); ok { h.Helper() }
	if assert.{{.DocInfo.Name}}(t, {{.ForwardedParams}}) { return }
	t.FailNow()
}

```



## Overview

This is a text file.

This file contains 6 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

