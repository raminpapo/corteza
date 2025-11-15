# dal_crud_driver_test.go

## File Metadata
- **Path**: `server/tests/system/dal_crud_driver_test.go`
- **Size**: 464 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package system

import (
	"net/http"
	"testing"

	"github.com/cortezaproject/corteza/server/tests/helpers"
	jsonpath "github.com/steinfletcher/apitest-jsonpath"
)

func Test_dal_crud_driver_list(t *testing.T) {
	h := newHelper(t)

	h.apiInit().
		Get("/dal/drivers/").
		Expect(t).
		Status(http.StatusOK).
		Assert(helpers.AssertNoErrors).
		Assert(jsonpath.GreaterThan("$.response.set", 0)).
		Assert(jsonpath.Present("$.response.set[0].operations")).
		End()
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: Test_dal_crud_driver_list

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

