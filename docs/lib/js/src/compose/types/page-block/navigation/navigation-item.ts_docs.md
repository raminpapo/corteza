# navigation-item.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/navigation/navigation-item.ts`
- **Size**: 1,290 bytes
- **Language**: typescript
- **Lines**: 73

## Source Code

```typescript
import { Apply } from '../../../../cast'
import { PageBlock } from '../base'

interface DropdownItem {
  label: string;
  url: string;
  delimiter: boolean;
  target: string;
}

interface Dropdown {
  label: string;
  items: DropdownItem[]
}

interface ItemOptions {
  label: string;
  url: string;
  target: string;
  delimiter: boolean;
  pageID: string;
  displaySubPages: boolean;
  dropdown: Dropdown;
  align: string;
}

interface NavigationItemOptions {
  enabled: boolean;
  textColor: string;
  backgroundColor: string;
  item: ItemOptions;
}

export type NavigationItemInput = Partial<NavigationItem> | NavigationItem

const defOptions = {
  enabled: true,
  textColor: '#0B344E',
  backgroundColor: '',
  item: {
    label: '',
    url: '',
    target: '',
    delimiter: false,
    pageID: '',
    displaySubPages: false,
    align: 'bottom',
    dropdown: {
      label: '',
      items: [],
    },
  },
}

export default class NavigationItem {
  public type = ''

  public options: NavigationItemOptions = { ...defOptions }

  constructor (i?: NavigationItemInput) {
    this.apply(i)
  }

  apply (i?: NavigationItemInput): void {
    if (!i) return

    Apply(this, i, String, 'type')

    if (i.options) {
      this.options = { ...this.options, ...i.options }
    }
  }
}

```



## Overview

This is a typescript file.

This file contains 73 lines of typescript code.

## Detailed Analysis

**Exports**: NavigationItem

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

