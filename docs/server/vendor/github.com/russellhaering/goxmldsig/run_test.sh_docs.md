# run_test.sh

## File Metadata
- **Path**: `server/vendor/github.com/russellhaering/goxmldsig/run_test.sh`
- **Size**: 243 bytes
- **Language**: bash
- **Lines**: 12

## Source Code

```bash
#!/bin/bash
cd `dirname $0`
DIRS=`git grep -l 'func Test' | xargs dirname | sort -u`
for DIR in $DIRS
do
	echo
	echo "dir: $DIR"
	echo "======================================"
	pushd $DIR >/dev/null
	go test -v || exit 1
	popd >/dev/null
done

```



## Overview

!/bin/bash

This file contains 12 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

