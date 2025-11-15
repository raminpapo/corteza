# cpuid_other.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/sha256-simd/cpuid_other.go`
- **Size**: 929 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
// Minio Cloud Storage, (C) 2016 Minio, Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

// +build !386,!amd64,!arm,!arm64 arm64,!linux

package sha256

func cpuid(op uint32) (eax, ebx, ecx, edx uint32) {
	return 0, 0, 0, 0
}

func cpuidex(op, op2 uint32) (eax, ebx, ecx, edx uint32) {
	return 0, 0, 0, 0
}

func xgetbv(index uint32) (eax, edx uint32) {
	return 0, 0
}

func haveArmSha() bool {
	return false
}

```



## Overview

Minio Cloud Storage, (C) 2016 Minio, Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

+build !386,!amd64,!arm,!arm64 arm64,!linux

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: cpuid, cpuidex, xgetbv, haveArmSha

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

