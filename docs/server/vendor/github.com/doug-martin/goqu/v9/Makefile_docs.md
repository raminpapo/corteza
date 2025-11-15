# Makefile

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/Makefile`
- **Size**: 253 bytes
- **Language**: text
- **Lines**: 6

## Source Code

```text
#phony dependency task that does nothing
#"make executable" does not run if there is a ./executable directory, unless the task has a dependency
phony:

lint:
	docker run --rm -v ${CURDIR}:/app -w /app golangci/golangci-lint:v1.23.8 golangci-lint run -v

```



## Overview

phony dependency task that does nothing
"make executable" does not run if there is a ./executable directory, unless the task has a dependency

This file contains 6 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

