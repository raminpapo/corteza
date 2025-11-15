# module_field_mapping.go

## File Metadata
- **Path**: `server/federation/types/module_field_mapping.go`
- **Size**: 1,123 bytes
- **Language**: go
- **Lines**: 46

## Source Code

```go
package types

import (
	"database/sql/driver"
	"encoding/json"
	"github.com/cortezaproject/corteza/server/pkg/sql"
)

const (
	ModuleFieldMappingSetFindTypeOrigin ModuleFieldMappingSetFindType = iota
	ModuleFieldMappingSetFindTypeDestination
)

type (
	ModuleFieldMappingSet []*ModuleFieldMapping

	ModuleFieldMapping struct {
		Origin      ModuleField `json:"origin"`
		Destination ModuleField `json:"destination"`
	}

	ModuleFieldMappingSetFindType int
)

// Find looks up a origin or destination mapping
func (list *ModuleFieldMappingSet) FindByName(name string, findType ModuleFieldMappingSetFindType) (*ModuleFieldMapping, error) {
	for _, mfm := range *list {
		switch findType {

		case ModuleFieldMappingSetFindTypeOrigin:
			if mfm.Origin.Name == name {
				return mfm, nil
			}

		case ModuleFieldMappingSetFindTypeDestination:
			if mfm.Destination.Name == name {
				return mfm, nil
			}
		}
	}

	return nil, nil
}

func (list *ModuleFieldMappingSet) Scan(src any) error          { return sql.ParseJSON(src, list) }
func (list ModuleFieldMappingSet) Value() (driver.Value, error) { return json.Marshal(list) }

```



## Overview

This is a go file.

This file contains 46 lines of go code.

## Detailed Analysis

**Functions**: FindByName, Scan, Value

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

