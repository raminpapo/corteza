# text.go

## File Metadata
- **Path**: `server/system/renderer/text.go`
- **Size**: 708 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package renderer

import (
	"io"
	"io/ioutil"
	"text/template"

	"github.com/Masterminds/sprig"
)

func preprocPlainTemplate(tpl io.Reader, pp map[string]io.Reader) (*template.Template, error) {
	bb, err := ioutil.ReadAll(tpl)
	if err != nil {
		return nil, err
	}

	gtpl := template.New("text/plain_render").
		Funcs(sprig.TxtFuncMap()).
		Funcs(template.FuncMap{
			"env": envGetter(),
		})

	// Prep the original template
	t, err := gtpl.Parse(string(bb))
	if err != nil {
		return nil, err
	}

	// Prep partials
	for _, p := range pp {
		bb, err = ioutil.ReadAll(p)
		if err != nil {
			return nil, err
		}

		t, err = gtpl.Parse(string(bb))
		if err != nil {
			return nil, err
		}
	}

	return t, nil
}

```



## Overview

This is a go file.

This file contains 43 lines of go code.

## Detailed Analysis

**Functions**: preprocPlainTemplate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

