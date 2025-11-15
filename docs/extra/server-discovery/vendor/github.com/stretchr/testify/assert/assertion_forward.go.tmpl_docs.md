# assertion_forward.go.tmpl

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/stretchr/testify/assert/assertion_forward.go.tmpl`
- **Size**: 185 bytes
- **Language**: text
- **Lines**: 5

## Source Code

```text
{{.CommentWithoutT "a"}}
func (a *Assertions) {{.DocInfo.Name}}({{.Params}}) bool {
	if h, ok := a.t.(tHelper); ok { h.Helper() }
	return {{.DocInfo.Name}}(a.t, {{.ForwardedParams}})
}

```



## Overview

This is a text file.

This file contains 5 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

