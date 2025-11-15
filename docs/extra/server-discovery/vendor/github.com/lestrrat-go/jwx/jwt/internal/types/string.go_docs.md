# string.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwt/internal/types/string.go`
- **Size**: 839 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package types

import (
	"github.com/lestrrat-go/jwx/internal/json"

	"github.com/pkg/errors"
)

type StringList []string

func (l StringList) Get() []string {
	return []string(l)
}

func (l *StringList) Accept(v interface{}) error {
	switch x := v.(type) {
	case string:
		*l = StringList([]string{x})
	case []string:
		*l = StringList(x)
	case []interface{}:
		list := make(StringList, len(x))
		for i, e := range x {
			if s, ok := e.(string); ok {
				list[i] = s
				continue
			}
			return errors.Errorf(`invalid list element type %T`, e)
		}
		*l = list
	default:
		return errors.Errorf(`invalid type: %T`, v)
	}
	return nil
}

func (l *StringList) UnmarshalJSON(data []byte) error {
	var v interface{}
	if err := json.Unmarshal(data, &v); err != nil {
		return errors.Wrap(err, `failed to unmarshal data`)
	}
	return l.Accept(v)
}

```



## Overview

This is a go file.

This file contains 43 lines of go code.

## Detailed Analysis

**Types**: StringList

**Functions**: Get, Accept, UnmarshalJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

