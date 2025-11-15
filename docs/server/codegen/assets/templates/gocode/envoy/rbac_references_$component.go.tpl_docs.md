# rbac_references_$component.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/envoy/rbac_references_$component.go.tpl`
- **Size**: 803 bytes
- **Language**: text
- **Lines**: 32

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

import (
{{- range .imports }}
    {{ . }}
{{- end }}
)

{{- range .resources }}
// {{ .rbacRefFunc }} generates RBAC references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func {{ .rbacRefFunc }}({{- range .references }}{{ .param }} string, {{- end }}) (res *Ref, pp []*Ref, err error) {
	{{- range .references }}
		{{- if eq .refField "ID" }}
		if {{ .param }} != "*" {
			res = &Ref{ResourceType: types.{{ .expIdent }}ResourceType, Identifiers: MakeIdentifiers({{ .param }})}
		}
		{{- else }}
		if {{ .param }} != "*" {
			pp = append(pp, &Ref{ResourceType: types.{{ .expIdent }}ResourceType, Identifiers: MakeIdentifiers({{ .param }})})
		}
		{{- end }}
	{{- end }}

	return
}
{{- end }}

```



## Overview

This is a text file.

This file contains 32 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

