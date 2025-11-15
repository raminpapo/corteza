# test.sh

## File Metadata
- **Path**: `server/vendor/github.com/PaesslerAG/jsonpath/test.sh`
- **Size**: 304 bytes
- **Language**: bash
- **Lines**: 15

## Source Code

```bash
#!/bin/bash

# Script that runs tests, code coverage, and benchmarks all at once.

JSONPath_PATH=$HOME/gopath/src/github.com/PaesslerAG/jsonpath

# run the actual tests.
cd "${JSONPath_PATH}"
go test -bench=. -benchmem -coverprofile coverage.out
status=$?

if [ "${status}" != 0 ];
then
	exit $status
fi

```



## Overview

!/bin/bash
Script that runs tests, code coverage, and benchmarks all at once.

This file contains 15 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

