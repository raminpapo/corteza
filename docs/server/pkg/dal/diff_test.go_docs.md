# diff_test.go

## File Metadata
- **Path**: `server/pkg/dal/diff_test.go`
- **Size**: 2,025 bytes
- **Language**: go
- **Lines**: 116

## Source Code

```go
package dal

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func TestDiff_same(t *testing.T) {
	a := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}

	dd := a.Diff(a)
	require.Len(t, dd, 0)
}

func TestDiff_wrongAttrType(t *testing.T) {
	a := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}
	b := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeBlob{},
			Store: &CodecPlain{},
		}},
	}

	dd := a.Diff(b)
	require.Len(t, dd, 1)
	require.Equal(t, AttributeTypeMissmatch, dd[0].Type)
}

func TestDiff_removedAttr(t *testing.T) {
	a := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}, {
			Ident: "F2",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}
	b := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}

	dd := a.Diff(b)
	require.Len(t, dd, 1)
	require.Equal(t, AttributeMissing, dd[0].Type)
	require.NotNil(t, dd[0].Original)
	require.Nil(t, dd[0].Asserted)
}

func TestDiff_addedAttr(t *testing.T) {
	a := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}
	b := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}, {
			Ident: "F2",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}

	dd := a.Diff(b)
	require.Len(t, dd, 1)
	require.Equal(t, AttributeMissing, dd[0].Type)
	require.Nil(t, dd[0].Original)
	require.NotNil(t, dd[0].Asserted)
}

func TestDiff_changedCodec(t *testing.T) {
	a := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecPlain{},
		}},
	}
	b := &Model{
		Attributes: AttributeSet{{
			Ident: "F1",
			Type:  TypeText{},
			Store: &CodecRecordValueSetJSON{},
		}},
	}

	dd := a.Diff(b)
	require.Len(t, dd, 1)
	require.Equal(t, AttributeCodecMismatch, dd[0].Type)
}

```



## Overview

This is a go file.

This file contains 116 lines of go code.

## Detailed Analysis

**Functions**: TestDiff_same, TestDiff_wrongAttrType, TestDiff_removedAttr, TestDiff_addedAttr, TestDiff_changedCodec

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

