# attachment.cue

## File Metadata
- **Path**: `server/system/attachment.cue`
- **Size**: 950 bytes
- **Language**: text
- **Lines**: 69

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

attachment: {
	features: {
		labels: false
	}

	model: {
		attributes: {
			id: schema.IdField
			owner_id:   {
				storeIdent: "rel_owner",
				ident: "ownerID"
				schema.AttributeUserRef,
			}
			kind: {
				sortable: true
				dal: {}
			}
			url: {
				dal: {}
			}
			preview_url: {
				dal: {}
			}
			name: {
				sortable: true
				dal: {}
			}
			meta: {
				goType: "types.AttachmentMeta"
				dal: { type: "JSON", defaultEmptyObject: true }
				omitSetter: true
				omitGetter: true
			}
			created_at: schema.SortableTimestampNowField
			updated_at: schema.SortableTimestampNilField
			deleted_at: schema.SortableTimestampNilField
		}

		indexes: {
			"primary": { attribute: "id" }
		}
	}

	envoy: {
		omit: true
	}

	filter: {
		struct: {
			kind: {}
		}

		byValue: ["kind"]
	}

	store: {
		api: {
			lookups: [
				{ fields: ["id"] },
			]
		}
	}
}

```



## Overview

This is a text file.

This file contains 69 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

