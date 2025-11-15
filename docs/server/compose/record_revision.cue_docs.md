# record_revision.cue

## File Metadata
- **Path**: `server/compose/record_revision.cue`
- **Size**: 778 bytes
- **Language**: text
- **Lines**: 45

## Source Code

```text
package compose

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

record_revision: {
	model: {
		ident: "compose_record_revisions"
		omitGetterSetter: true

		attributes: {
			id: schema.IdField
			timestamp: schema.SortableTimestampField & { storeIdent: "ts" }
			rel_resource: {
			 	ident: "resourceID",
				goType: "uint64",
				dal: { type: "ID" }
			}
			revision: {
				goType: "uint"
				dal: { type: "Number", meta: { "rdbms:type": "integer" } }
			}
			operation: {
				dal: {}
			}
			rel_user:   schema.AttributeUserRef
			delta: {
				goType: "types.RecordValueSet",
				dal: { type: "JSON", defaultEmptyObject: true }
			}
			comment: {
				dal: {}
			}
		}

		indexes: {
			"primary": { attribute: "id" }
		}
	}

	envoy: {
		omit: true
	}
}

```



## Overview

This is a text file.

This file contains 45 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

