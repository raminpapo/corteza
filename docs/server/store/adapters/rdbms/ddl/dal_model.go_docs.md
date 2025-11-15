# dal_model.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/ddl/dal_model.go`
- **Size**: 1,587 bytes
- **Language**: go
- **Lines**: 70

## Source Code

```go
package ddl

import (
	"context"
	"fmt"
	"github.com/cortezaproject/corteza/server/pkg/dal"
)

// CreateModel creates table with columns and indexes that match Model definition
func CreateModel(ctx context.Context, dd DataDefiner, m *dal.Model) (err error) {
	var (
		t *Table
	)

	if t, err = dd.ConvertModel(m); err != nil {
		return err
	}

	if err = dd.TableCreate(ctx, t); err != nil {
		return err
	}

	if err = EnsureIndexes(ctx, dd, m.Indexes...); err != nil {
		return
	}

	return
}

func DeleteModel(ctx context.Context, dd DataDefiner, m *dal.Model) (err error) {
	return fmt.Errorf("not implemented")
}

// UpdateModel alters existing table's columns and indexes to match Model definition
func UpdateModel(ctx context.Context, dd DataDefiner, m *dal.Model) (err error) {
	var (
		t        *Table
		col      *Column
		colIdent string
	)

	if t, err = dd.TableLookup(ctx, m.Ident); err != nil {
		return err
	}

	// @todo check model against table structure
	for _, attr := range m.Attributes {
		// iterate over attributes and check if they exist in the table
		colIdent = attr.StoreIdent()
		col = t.ColumnByIdent(colIdent)
		if col != nil {
			// @todo check if column type matches
			// @todo check if column is nullable
			continue
		}

		// @todo add column to table
		return fmt.Errorf("column %q on table %q not found; adding columns is not yet supported", attr.Ident, m.Ident)
	}

	if err = EnsureIndexes(ctx, dd, m.Indexes...); err != nil {
		return
	}

	return
}

func EnsureIndexes(ctx context.Context, dd DataDefiner, ii ...*dal.Index) (err error) {
	return nil
}

```



## Overview

This is a go file.

This file contains 70 lines of go code.

## Detailed Analysis

**Types**: matches

**Functions**: CreateModel, DeleteModel, UpdateModel, EnsureIndexes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

