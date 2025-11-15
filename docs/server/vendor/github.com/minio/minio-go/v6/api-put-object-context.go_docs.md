# api-put-object-context.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/minio-go/v6/api-put-object-context.go`
- **Size**: 1,124 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
/*
 * MinIO Go Library for Amazon S3 Compatible Cloud Storage
 * Copyright 2017 MinIO, Inc.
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
	"io"
)

// PutObjectWithContext - Identical to PutObject call, but accepts context to facilitate request cancellation.
func (c Client) PutObjectWithContext(ctx context.Context, bucketName, objectName string, reader io.Reader, objectSize int64,
	opts PutObjectOptions) (n int64, err error) {
	err = opts.validate()
	if err != nil {
		return 0, err
	}
	return c.putObjectCommon(ctx, bucketName, objectName, reader, objectSize, opts)
}

```



## Overview



This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: PutObjectWithContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

