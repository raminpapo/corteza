# feed-record.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/geometry/feed-record.ts`
- **Size**: 901 bytes
- **Language**: typescript
- **Lines**: 35

## Source Code

```typescript
import { Record } from '../../record'
import { Namespace } from '../../namespace'
import { Module } from '../../module'
import { Compose as ComposeAPI } from '../../../../api-clients'

interface FeedOptions {
  color: string;
  prefilter: string;
}

interface Feed {
  titleField: string;
  options: FeedOptions;
}

interface Range {
  end: Date;
  start: Date;
}

export async function RecordFeed ($ComposeAPI: ComposeAPI, module: Module, namespace: Namespace, feed: Feed, options = {}): Promise<any[]> {
  // Params for record fetching
  const params = {
    namespaceID: namespace.namespaceID,
    moduleID: module.moduleID,
    query: feed.options.prefilter,
  }

  const events: Array<any> = []
  return $ComposeAPI.recordList(params, options).then(({ set }) => {
    return (set as Array<{ recordID: string }>)
      // cast & freeze
      .map(r => Object.freeze(new Record(module, r)))
  })
}

```



## Overview

This is a typescript file.

This file contains 35 lines of typescript code.

## Detailed Analysis

**Functions**: RecordFeed

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

