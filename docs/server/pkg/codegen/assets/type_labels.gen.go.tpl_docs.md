# type_labels.gen.go.tpl

## File Metadata
- **Path**: `server/pkg/codegen/assets/type_labels.gen.go.tpl`
- **Size**: 877 bytes
- **Language**: text
- **Lines**: 38

## Source Code

```text
package {{ .Package }}

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//
// Definitions file that controls how this file is generated:
// {{ .Source }}


{{ range $name, $set := .Types }}
{{ if $set.LabelResourceType }}
// SetLabel adds new label to label map
func (m *{{ $name }}) SetLabel(key string, value string) {
	if m.Labels == nil {
		m.Labels = make(map[string]string)
	}

	m.Labels[key] = value
}

// GetLabels adds new label to label map
func (m {{ $name }}) GetLabels() map[string]string {
	return m.Labels
}

// GetLabels adds new label to label map
func ({{ $name }}) LabelResourceKind() string {
	return {{ printf "%q" $set.LabelResourceType }}
}

// GetLabels adds new label to label map
func (m {{ $name }}) LabelResourceID() uint64 {
	return m.ID
}
{{ end }}
{{ end }}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

Definitions file that controls how this file is generated:
{{ .Source }}

This file contains 38 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

