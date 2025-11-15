# resource_translation.gen.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/resource_translation.gen.go`
- **Size**: 2,530 bytes
- **Language**: go
- **Lines**: 80

## Source Code

```go
package resource

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//

import (
	systemTypes "github.com/cortezaproject/corteza/server/system/types"
)

func (r *ComposeChart) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	tmp, err := r.encodeTranslations()
	return append(out, tmp...), err

}
func (r *ComposeModule) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	tmp, err := r.encodeTranslations()
	return append(out, tmp...), err

}
func (r *ComposeModuleField) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	return out, nil
}
func (r *ComposeNamespace) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	return out, nil
}
func (r *ComposePage) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	tmp, err := r.encodeTranslations()
	return append(out, tmp...), err

}
func (r *ComposePageLayout) EncodeTranslations() ([]*ResourceTranslation, error) {
	out := make([]*ResourceTranslation, 0, 10)

	rr := r.Res.EncodeTranslations()
	rr.SetLanguage(defaultLanguage)
	res, ref, pp := r.ResourceTranslationParts()
	out = append(out, NewResourceTranslation(systemTypes.FromLocale(rr), res, ref, pp...))

	tmp, err := r.encodeTranslations()
	return append(out, tmp...), err

}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.


This file contains 80 lines of go code.

## Detailed Analysis

**Functions**: EncodeTranslations, EncodeTranslations, EncodeTranslations, EncodeTranslations, EncodeTranslations, EncodeTranslations

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

