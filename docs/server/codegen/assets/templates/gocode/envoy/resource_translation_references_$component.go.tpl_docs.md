# resource_translation_references_$component.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/envoy/resource_translation_references_$component.go.tpl`
- **Size**: 642 bytes
- **Language**: text
- **Lines**: 24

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
// {{ .resTrRefFunc }} generates Locale references
//
// This function is auto-generated
func {{ .resTrRefFunc }}({{- range .references }}{{ .param }} string, {{- end }} self string) (res *Ref, pp []*Ref, err error) {
	res = &Ref{ResourceType: types.{{ .expIdent }}ResourceType, Identifiers: MakeIdentifiers(self)}

	{{- range .references }}
		pp = append(pp, &Ref{ResourceType: types.{{ .expIdent }}ResourceType, Identifiers: MakeIdentifiers({{ .param }})})
	{{- end }}

	return
}
{{- end }}

```



## Overview

This is a text file.

This file contains 24 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

