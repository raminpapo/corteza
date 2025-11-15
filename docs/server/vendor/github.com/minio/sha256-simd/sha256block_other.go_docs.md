# sha256block_other.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/sha256-simd/sha256block_other.go`
- **Size**: 882 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
//+build appengine noasm !amd64,!arm64

/*
 * Minio Cloud Storage, (C) 2019 Minio, Inc.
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
 */

package sha256

func blockAvx2Go(dig *digest, p []byte) {}
func blockAvxGo(dig *digest, p []byte)  {}
func blockSsseGo(dig *digest, p []byte) {}
func blockShaGo(dig *digest, p []byte)  {}
func blockArmGo(dig *digest, p []byte)  {}

```



## Overview

+build appengine noasm !amd64,!arm64


This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: blockAvx2Go, blockAvxGo, blockSsseGo, blockShaGo, blockArmGo

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

