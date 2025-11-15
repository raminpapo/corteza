# assertion_format.go.tmpl

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/stretchr/testify/assert/assertion_format.go.tmpl`
- **Size**: 184 bytes
- **Language**: text
- **Lines**: 5

## Source Code

```text
{{.CommentFormat}}
func {{.DocInfo.Name}}f(t TestingT, {{.ParamsFormat}}) bool {
	if h, ok := t.(tHelper); ok { h.Helper() }
	return {{.DocInfo.Name}}(t, {{.ForwardedParamsFormat}})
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

