# dal_schema_alteration_test.go

## File Metadata
- **Path**: `server/system/service/dal_schema_alteration_test.go`
- **Size**: 1,609 bytes
- **Language**: go
- **Lines**: 84

## Source Code

```go
package service

import (
	"reflect"
	"testing"

	"github.com/cortezaproject/corteza/server/system/types"
)

func TestAppliableAlterations(t *testing.T) {
	n := now()
	tcc := []struct {
		name string
		in   types.DalSchemaAlterationSet
		out  types.DalSchemaAlterationSet
	}{
		{
			name: "empty",
			in:   types.DalSchemaAlterationSet{},
			out:  types.DalSchemaAlterationSet{},
		},
		{
			name: "filter out completed",
			in: types.DalSchemaAlterationSet{
				{},
				{CompletedAt: n},
			},
			out: types.DalSchemaAlterationSet{
				{},
			},
		},
		{
			name: "filter out dismissed",
			in: types.DalSchemaAlterationSet{
				{},
				{DismissedAt: n},
			},
			out: types.DalSchemaAlterationSet{
				{},
			},
		},
		{
			name: "filter out when dependency on missing",
			in: types.DalSchemaAlterationSet{
				{},
				{DependsOn: 1},
			},
			out: types.DalSchemaAlterationSet{
				{},
			},
		},
		{
			name: "include when dependency present",
			in: types.DalSchemaAlterationSet{
				{ID: 1},
				{DependsOn: 1},
			},
			out: types.DalSchemaAlterationSet{
				{ID: 1},
				{DependsOn: 1},
			},
		},
		{
			name: "include when dependency present but excluded",
			in: types.DalSchemaAlterationSet{
				{ID: 1, CompletedAt: n, DismissedAt: n},
				{DependsOn: 1},
			},
			out: types.DalSchemaAlterationSet{
				{DependsOn: 1},
			},
		},
	}

	svc := dalSchemaAlteration{}
	for _, tc := range tcc {
		t.Run(tc.name, func(t *testing.T) {
			got := svc.appliableAlterations(tc.in...)
			if !reflect.DeepEqual(got, tc.out) {
				t.Errorf("appliableAlterations() = %v, want %v", got, tc.out)
			}
		})
	}
}

```



## Overview

This is a go file.

This file contains 84 lines of go code.

## Detailed Analysis

**Functions**: TestAppliableAlterations

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

