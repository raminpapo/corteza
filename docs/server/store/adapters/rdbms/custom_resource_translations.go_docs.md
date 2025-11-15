# custom_resource_translations.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/custom_resource_translations.go`
- **Size**: 875 bytes
- **Language**: go
- **Lines**: 37

## Source Code

```go
package rdbms

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/locale"
	"github.com/cortezaproject/corteza/server/system/types"
	"golang.org/x/text/language"
)

func (s Store) TransformResource(ctx context.Context, lang language.Tag) (out map[string]map[string]*locale.ResourceTranslation, err error) {
	out = make(map[string]map[string]*locale.ResourceTranslation)
	var cc types.ResourceTranslationSet
	var ok bool

	cc, _, err = s.SearchResourceTranslations(ctx, types.ResourceTranslationFilter{
		Lang: lang.String(),
	})
	if err != nil {
		return
	}

	for _, c := range cc {
		if _, ok = out[c.Resource]; !ok {
			out[c.Resource] = make(map[string]*locale.ResourceTranslation)
		}

		out[c.Resource][c.K] = &locale.ResourceTranslation{
			Resource: c.Resource,
			Lang:     c.Lang.String(),
			Key:      c.K,
			Msg:      c.Message,
		}
	}

	return
}

```



## Overview

This is a go file.

This file contains 37 lines of go code.

## Detailed Analysis

**Functions**: TransformResource

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

