# regex.go

## File Metadata
- **Path**: `server/vendor/google.golang.org/grpc/internal/grpcutil/regex.go`
- **Size**: 910 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
/*
 *
 * Copyright 2021 gRPC authors.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package grpcutil

import "regexp"

// FullMatchWithRegex returns whether the full text matches the regex provided.
func FullMatchWithRegex(re *regexp.Regexp, text string) bool {
	if len(text) == 0 {
		return re.MatchString(text)
	}
	re.Longest()
	rem := re.FindString(text)
	return len(rem) == len(text)
}

```



## Overview



This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: FullMatchWithRegex

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

