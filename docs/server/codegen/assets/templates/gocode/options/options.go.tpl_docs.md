# options.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/options/options.go.tpl`
- **Size**: 959 bytes
- **Language**: text
- **Lines**: 54

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

{{ if .imports }}
import (
{{- range .imports }}
    {{ . }}
{{- end }}
)
{{- end }}

type (
	{{ range .groups }}
    {{ .struct }} struct {
      {{- range .options }}
        {{ .expIdent }} {{ .type }} `env:"{{ .env }}"`
      {{- end }}
    }
	{{ end }}
)

{{ range .groups }}
	// {{ .func }} initializes and returns a {{ .struct }} with default values
	//
	// This function is auto-generated
	func {{ .func }}() (o *{{ .struct }}) {
			o = &{{ .struct }}{
				{{- range  .options }}
					{{- if or .default }}
						{{ .expIdent }}: {{ .default }},
					{{- end }}
				{{- end }}
			}

			// Custom defaults
			func(o interface{}) {
				if def, ok := o.(interface{ Defaults() }); ok {
					def.Defaults()
				}
			}(o)

			fill(o)

			// Custom cleanup
			func(o interface{}) {
				if def, ok := o.(interface{ Cleanup() }); ok {
					def.Cleanup()
				}
			}(o)

			return
	}
{{ end }}

```



## Overview

This is a text file.

This file contains 54 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

