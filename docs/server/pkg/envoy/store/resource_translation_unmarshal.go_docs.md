# resource_translation_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/resource_translation_unmarshal.go`
- **Size**: 732 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newResourceTranslation(l types.ResourceTranslationSet) (*resourceTranslation, error) {
	res := l[0].Resource
	_, ref, pp, err := resource.ParseResourceTranslation(res)

	return &resourceTranslation{
		locales: l,

		refResourceTranslation: res,
		refLocaleRes:           ref,

		refPathRes: pp,
	}, err
}

func (lr *resourceTranslation) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewResourceTranslation(lr.locales, lr.refResourceTranslation, lr.refLocaleRes, lr.refPathRes...),
	)
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: newResourceTranslation, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

