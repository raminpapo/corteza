# update.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/update.go`
- **Size**: 1,633 bytes
- **Language**: go
- **Lines**: 69

## Source Code

```go
package exp

import (
	"reflect"
	"sort"

	"github.com/doug-martin/goqu/v9/internal/errors"
	"github.com/doug-martin/goqu/v9/internal/util"
)

type (
	update struct {
		col IdentifierExpression
		val interface{}
	}
)

func set(col IdentifierExpression, val interface{}) UpdateExpression {
	return update{col: col, val: val}
}

func NewUpdateExpressions(update interface{}) (updates []UpdateExpression, err error) {
	if u, ok := update.(UpdateExpression); ok {
		updates = append(updates, u)
		return updates, nil
	}
	updateValue := reflect.Indirect(reflect.ValueOf(update))
	switch updateValue.Kind() {
	case reflect.Map:
		keys := util.ValueSlice(updateValue.MapKeys())
		sort.Sort(keys)
		for _, key := range keys {
			updates = append(updates, ParseIdentifier(key.String()).Set(updateValue.MapIndex(key).Interface()))
		}
	case reflect.Struct:
		return getUpdateExpressionsStruct(updateValue)
	default:
		return nil, errors.New("unsupported update interface type %+v", updateValue.Type())
	}
	return updates, nil
}

func getUpdateExpressionsStruct(value reflect.Value) (updates []UpdateExpression, err error) {
	r, err := NewRecordFromStruct(value.Interface(), false, true)
	if err != nil {
		return updates, err
	}
	cols := r.Cols()
	for _, col := range cols {
		updates = append(updates, ParseIdentifier(col).Set(r[col]))
	}
	return updates, nil
}

func (u update) Expression() Expression {
	return u
}

func (u update) Clone() Expression {
	return update{col: u.col.Clone().(IdentifierExpression), val: u.val}
}

func (u update) Col() IdentifierExpression {
	return u.col
}

func (u update) Val() interface{} {
	return u.val
}

```



## Overview

This is a go file.

This file contains 69 lines of go code.

## Detailed Analysis

**Functions**: set, NewUpdateExpressions, getUpdateExpressionsStruct, Expression, Clone, Col, Val

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

