# $component_resources.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/types/$component_resources.go.tpl`
- **Size**: 149 bytes
- **Language**: text
- **Lines**: 9

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

const (
{{- range .types }}
	{{ .const }} = {{ printf "%q" .type }}
{{- end }}
)

```



## Overview

This is a text file.

This file contains 9 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

