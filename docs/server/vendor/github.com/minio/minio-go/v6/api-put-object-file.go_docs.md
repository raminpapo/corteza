# api-put-object-file.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/minio-go/v6/api-put-object-file.go`
- **Size**: 990 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
/*
 * MinIO Go Library for Amazon S3 Compatible Cloud Storage
 * Copyright 2015-2017 MinIO, Inc.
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

package minio

import (
	"context"
)

// FPutObject - Create an object in a bucket, with contents from file at filePath
func (c Client) FPutObject(bucketName, objectName, filePath string, opts PutObjectOptions) (n int64, err error) {
	return c.FPutObjectWithContext(context.Background(), bucketName, objectName, filePath, opts)
}

```



## Overview



This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: FPutObject

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

