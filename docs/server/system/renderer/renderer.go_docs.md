# renderer.go

## File Metadata
- **Path**: `server/system/renderer/renderer.go`
- **Size**: 1,218 bytes
- **Language**: go
- **Lines**: 57

## Source Code

```go
package renderer

import (
	"context"
	"fmt"
	"io"

	"github.com/cortezaproject/corteza/server/pkg/options"
)

type (
	renderer struct {
		factories []driverFactory
	}
)

func Renderer(cfg options.TemplateOpt) *renderer {
	ff := make([]driverFactory, 0, 3)
	ff = append(ff, newGenericText(), newGenericHTML())
	if cfg.RendererGotenbergEnabled {
		ff = append(ff, newGotenbergPDF(cfg.RendererGotenbergAddress))
	}

	return &renderer{
		factories: ff,
	}
}

func (r *renderer) Render(ctx context.Context, pl *RendererPayload) (io.ReadSeeker, error) {
	for _, f := range r.factories {
		if f.CanRender(pl.TemplateType) && f.CanProduce(pl.TargetType) {
			pp := make(map[string]io.Reader)
			for _, prt := range pl.Partials {
				pp[prt.Handle] = prt.Template
			}
			dpl := &driverPayload{
				Template:    pl.Template,
				Variables:   pl.Variables,
				Options:     pl.Options,
				Partials:    pp,
				Attachments: pl.Attachments,
			}

			return f.Driver().Render(ctx, dpl)
		}
	}

	return nil, fmt.Errorf("rendering failed: driver not found")
}

func (r *renderer) Drivers() []DriverDefinition {
	dd := make([]DriverDefinition, len(r.factories))
	for i, f := range r.factories {
		dd[i] = f.Define()
	}
	return dd
}

```



## Overview

This is a go file.

This file contains 57 lines of go code.

## Detailed Analysis

**Functions**: Renderer, Render, Drivers

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

