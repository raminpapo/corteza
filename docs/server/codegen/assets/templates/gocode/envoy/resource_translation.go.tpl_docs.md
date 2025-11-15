# resource_translation.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/envoy/resource_translation.go.tpl`
- **Size**: 641 bytes
- **Language**: text
- **Lines**: 25

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

import (
	systemTypes "github.com/cortezaproject/corteza/server/system/types"
)

{{- range .resources }}
func (r *{{ .expIdent }}) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))
{{ if .extended }}
	tmp, err := r.encodeTranslations()
	return append(out, tmp...), err
{{ else }}
	return out, nil
{{- end }}
}
{{- end }}


```



## Overview

This is a text file.

This file contains 25 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

