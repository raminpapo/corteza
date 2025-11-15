# $component_init.go.tpl

## File Metadata
- **Path**: `server/codegen/assets/templates/gocode/dal/$component_init.go.tpl`
- **Size**: 372 bytes
- **Language**: text
- **Lines**: 26

## Source Code

```text
package {{ .package }}

{{ template "gocode/header-gentext.tpl" }}

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/dal"
{{- range .imports }}
    {{ . }}
{{- end }}
)


type (
	modelReplacer interface  {
		ReplaceModel(ctx context.Context, model *dal.Model) (err error)
	}
)

var (
	models []*dal.Model
)

func Models() dal.ModelSet {
	return models
}

```



## Overview

This is a text file.

This file contains 26 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

