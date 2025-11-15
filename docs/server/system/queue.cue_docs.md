# queue.cue

## File Metadata
- **Path**: `server/system/queue.cue`
- **Size**: 1,772 bytes
- **Language**: text
- **Lines**: 100

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

queue: {
	features: {
		labels: false
	}

	model: {
		ident: "queue_settings"
		attributes: {
			id: schema.IdField
			consumer: {
				sortable: true,
				goType: "string"
				dal: {}
			}
			queue: {
				sortable: true,
				goType: "string"
				dal: {}
				envoy: {
					identifier: true
				}
			}
			meta: {
				goType: "types.QueueMeta"
				dal: { type: "JSON", defaultEmptyObject: true }
				omitSetter: true
				omitGetter: true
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
			queue_id: {goType: "[]uint64", ident: "queueID", storeIdent: "id"}
			query: {goType: "string"}
			deleted: {goType: "filter.State", storeIdent: "deleted_at"}
		}

		query: ["queue", "consumer"]
		byValue: ["queue_id"]
		byNilState: ["deleted"]
	}

	envoy: {
		yaml: {
			supportMappedInput: true
			mappedField: "Queue"
			identKeyAlias: []
		}
		store: {
			handleField: ""
		}
	}

	rbac: {
		operations: {
			"read": description:        "Read queue"
			"update": description:      "Update queue"
			"delete": description:      "Delete queue"
			"queue.read": description:  "Read from queue"
			"queue.write": description: "Write to queue"
		}
	}

	store: {

		api: {
			lookups: [
				{
					fields: ["id"]
					description: """
						searches for queue by ID
						"""
				}, {
					fields: ["queue"]
					description: """
						searches for queue by queue name
						"""
				},
			]
		}
	}
}

```



## Overview

This is a text file.

This file contains 100 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

