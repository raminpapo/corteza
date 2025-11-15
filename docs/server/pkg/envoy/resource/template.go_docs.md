# template.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/template.go`
- **Size**: 1,403 bytes
- **Language**: go
- **Lines**: 73

## Source Code

```go
package resource

import (
	"fmt"
	"strconv"

	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	// Template represents a Template
	Template struct {
		*base
		Res *types.Template
	}
)

func NewTemplate(t *types.Template) *Template {
	r := &Template{base: &base{}}
	r.SetResourceType(types.TemplateResourceType)
	r.Res = t

	r.AddIdentifier(identifiers(t.Handle, t.Meta.Short, t.ID)...)

	// Initial timestamps
	r.SetTimestamps(MakeTimestampsCUDAS(&t.CreatedAt, t.UpdatedAt, t.DeletedAt, nil, nil))

	return r
}

func (r *Template) Resource() interface{} {
	return r.Res
}

func (r *Template) SysID() uint64 {
	return r.Res.ID
}

func (r *Template) RBACParts() (resource string, ref *Ref, path []*Ref) {
	ref = r.Ref()
	path = nil
	resource = fmt.Sprintf(types.TemplateRbacResourceTpl(), types.TemplateResourceType, firstOkString(strconv.FormatUint(r.Res.ID, 10), r.Res.Handle))

	return
}

// FindTemplate looks for the template in the resources
func FindTemplate(rr InterfaceSet, ii Identifiers) (u *types.Template) {
	var tRes *Template

	rr.Walk(func(r Interface) error {
		tr, ok := r.(*Template)
		if !ok {
			return nil
		}

		if tr.Identifiers().HasAny(ii) {
			tRes = tr
		}
		return nil
	})

	// Found it
	if tRes != nil {
		return tRes.Res
	}

	return nil
}

func TemplateErrUnresolved(ii Identifiers) error {
	return fmt.Errorf("template unresolved %v", ii.StringSlice())
}

```



## Overview

This is a go file.

This file contains 73 lines of go code.

## Detailed Analysis

**Functions**: NewTemplate, Resource, SysID, RBACParts, FindTemplate, TemplateErrUnresolved

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

