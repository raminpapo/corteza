# utils.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/envoy/utils.go.tpl`
- **Size**: 760 bytes
- **Language**: text
- **Lines**: 33

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

import (
{{- range .imports }}
    "{{ . }}"
{{- end }}
)

var (
  // needyResources is a list of resources that require a parent resource
  //
  // This list is primarily used when figuring out what nodes the dep. graph
  // should return when traversing.
  needyResources = map[string]bool{
{{- range .components -}}
{{- range .resources -}}
  {{- if not .parents }}
    {{continue}}
  {{- end }}
  "{{ .fqrt }}": true,
{{- end }}
{{- end }}
    "corteza::compose:record-datasource": true,
  }

  // superNeedyResources is the second level of filtering in case the first
  // pass removes everything
  superNeedyResources = map[string]bool{
    "corteza::compose:module-field": true,
  }
)

```



## Overview

This is a text file.

This file contains 33 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

