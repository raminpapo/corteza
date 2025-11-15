# data_privacy_request_comment.cue

## File Metadata
- **Path**: `server/system/data_privacy_request_comment.cue`
- **Size**: 964 bytes
- **Language**: text
- **Lines**: 57

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

data_privacy_request_comment: {
	features: {
		labels: false
	}

	model: {
		attributes: {
			id: schema.IdField
			request_id: {
				ident: "requestID",
				goType: "uint64",
				storeIdent: "rel_request"
				dal: { type: "Ref", refModelResType: "corteza::system:user" }
			}
			comment: {
				goType: "string"
				dal: {}
			}

			created_at: schema.SortableTimestampNowField
			updated_at: schema.SortableTimestampNilField
			deleted_at: schema.SortableTimestampNilField
			created_by: schema.AttributeUserRef
			updated_by: schema.AttributeUserRef
			deleted_by: schema.AttributeUserRef
		}

		indexes: {
			"primary": { attribute: "id" }
		}
	}

	filter: {
		struct: {
			request_id: {goType: "[]uint64", ident: "requestID", storeIdent: "rel_request" }
		}

		query: []
		byValue: ["request_id"]
	}

	envoy: {
		omit: true
	}

	store: {
		api: {
			functions: []
		}
	}
}

```



## Overview

This is a text file.

This file contains 57 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

