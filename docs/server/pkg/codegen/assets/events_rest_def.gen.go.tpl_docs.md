# events_rest_def.gen.go.tpl

## File Metadata
- **Path**: `server/pkg/codegen/assets/events_rest_def.gen.go.tpl`
- **Size**: 1,175 bytes
- **Language**: text
- **Lines**: 45

## Source Code

```text
package rest

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.

func getEventTypeDefinitions() []eventTypeDef {
	return []eventTypeDef{
	{{ range .Definitions }}
		{{ range $r := .Resources }}
		{{ template "eventTypeDefinitions" dict "res" $r "type" "on"     "types" .On          }}
		{{ template "eventTypeDefinitions" dict "res" $r "type" "before" "types" .BeforeAfter }}
		{{ template "eventTypeDefinitions" dict "res" $r "type" "after"  "types" .BeforeAfter }}
		{{ end }}
	{{ end }}
	}
}

{{ define "eventTypeDefinitions" }}
	{{ range $ev := $.types }}
	{
		ResourceType: {{ printf "%q" $.res.ResourceString }},
		EventType: {{ printf "%q"  (camelCase $.type $ev) }},
		Properties: []eventTypePropertyDef{
		{{ range $.res.Properties }}
		{{ if not .Internal }}
			{
				Name: {{ printf "%q" .Name }},
				Type: {{ printf "%q" .ExprType }},
				Immutable: {{ printf "%v" .Immutable }},
			},
		{{ end }}
		{{ end }}
		},
		Constraints: []eventTypeConstraintDef{
		{{ range $.res.Constraints }}
			{
				Name: {{ printf "%q" .Name }},
			},
		{{ end }}
		},
	},
	{{ end }}
{{ end }}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

This file contains 45 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

