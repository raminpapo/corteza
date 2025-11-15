# data_privacy_request.cue

## File Metadata
- **Path**: `server/system/data_privacy_request.cue`
- **Size**: 1,885 bytes
- **Language**: text
- **Lines**: 99

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

data_privacy_request: {
	features: {
		labels: false
	}

	model: {
		omitGetterSetter: true
		attributes: {
			id: schema.IdField

			kind: {
				goType: "types.RequestKind",
				sortable: true
				dal: {}
			}

			status: {
				goType: "types.RequestStatus",
				sortable: true
				dal: { type: "Text", length: 64 }

			}
			payload: {
				goType: "types.DataPrivacyRequestPayloadSet"
				dal: { type: "JSON" }
			}

			requested_at: schema.SortableTimestampField
			requested_by: {
				goType: "uint64"
				dal: { type: "Ref", refModelResType: "corteza::system:user" }
			}

			completed_at: schema.SortableTimestampNilField
			completed_by: {
				goType: "uint64"
				dal: { type: "Ref", refModelResType: "corteza::system:user" }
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
			request_id: {goType: "[]uint64", ident: "requestID", storeIdent: "id" }
			requested_by: {goType: "[]uint64", ident: "requestedBy" }
			kind: {goType: "[]types.RequestKind"}
			status: {goType: "[]types.RequestStatus"}
		}

		query: ["kind", "status"]
		byValue: ["kind", "status", "requested_by"]
	}

	rbac: {
		operations: {
			read:
				description: "Read data privacy request"
			approve:
				description: "Approve/Reject data privacy request"
		}
	}

	envoy: {
		omit: true
	}

	store: {
		api: {
			lookups: [
				{
					fields: ["id"]
					description: """
						searches for data privacy request by ID

						It returns data privacy request even if deleted
						"""
				}
			]
			functions: []
		}
	}
}

```



## Overview

This is a text file.

This file contains 99 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

