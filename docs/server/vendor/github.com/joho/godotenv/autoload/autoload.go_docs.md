# autoload.go

## File Metadata
- **Path**: `server/vendor/github.com/joho/godotenv/autoload/autoload.go`
- **Size**: 232 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package autoload

/*
	You can just read the .env file on import just by doing

		import _ "github.com/joho/godotenv/autoload"

	And bob's your mother's brother
*/

import "github.com/joho/godotenv"

func init() {
	godotenv.Load()
}

```



## Overview



This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

