# checklicense.sh

## File Metadata
- **Path**: `extra/server-discovery/vendor/go.uber.org/zap/checklicense.sh`
- **Size**: 294 bytes
- **Language**: bash
- **Lines**: 17

## Source Code

```bash
#!/bin/bash -e

ERROR_COUNT=0
while read -r file
do
	case "$(head -1 "${file}")" in
		*"Copyright (c) "*" Uber Technologies, Inc.")
			# everything's cool
			;;
		*)
			echo "$file is missing license header."
			(( ERROR_COUNT++ ))
			;;
	esac
done < <(git ls-files "*\.go")

exit $ERROR_COUNT

```



## Overview

!/bin/bash -e

This file contains 17 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

