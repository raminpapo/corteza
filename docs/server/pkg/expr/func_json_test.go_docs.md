# func_json_test.go

## File Metadata
- **Path**: `server/pkg/expr/func_json_test.go`
- **Size**: 592 bytes
- **Language**: go
- **Lines**: 37

## Source Code

```go
package expr

func Example_toJSON() {
	var (
		p = map[string]interface{}{
			"vars": Must(NewVars(
				&Vars{value: map[string]TypedValue{
					"k1": &String{value: "v1"},
					"k2": &String{value: "v2"},
				}},
			)),
		}
	)

	eval(`toJSON(vars)`, p)

	// output:
	// {"k1":{"@value":"v1","@type":"String"},"k2":{"@value":"v2","@type":"String"}}
}

func Example_kv_toJSON() {
	var (
		p = map[string]interface{}{
			"kv": Must(NewKV(
				&KV{value: map[string]string{
					"k1": "v1",
					"k2": "v2",
				}},
			)),
		}
	)

	eval(`toJSON(kv)`, p)

	// output:
	// {"k1":"v1","k2":"v2"}
}

```



## Overview

This is a go file.

This file contains 37 lines of go code.

## Detailed Analysis

**Functions**: Example_toJSON, Example_kv_toJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

