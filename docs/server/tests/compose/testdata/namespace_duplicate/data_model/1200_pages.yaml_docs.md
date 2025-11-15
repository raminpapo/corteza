# 1200_pages.yaml

## File Metadata
- **Path**: `server/tests/compose/testdata/namespace_duplicate/data_model/1200_pages.yaml`
- **Size**: 873 bytes
- **Language**: yaml
- **Lines**: 47

## Source Code

```yaml
namespace: ns1
pages:
  pg1:
    title: pg1 title
    blocks:
    - title: pg1 b1
      kind: Content
      xywh: [0, 0, 1, 1]
      options:
        body: pg1 b1 content body

    - title: pg1 b2
      kind: RecordList
      xywh: [0, 1, 1, 1]
      options:
        module: mod1
        fields:
        - name: f1
        - name: f2
      variants:
        bodyBg: white
        border: primary
        headerBg: white
        headerText: primary

    - title: pg1 b3
      kind: Chart
      xywh: [0, 2, 1, 1]
      options:
        chart: chr1
      variants:
        bodyBg: white
        border: primary
        headerBg: white
        headerText: primary

  rpg2:
    handle: rpg2
    module: mod1
    title: Record page for module "mod1"
    blocks:
    - title: rpg2 b1 title
      kind: Record
      options:
        fields:
        - name: f1
        - name: f2

```



## Overview

This is a yaml file.

This file contains 47 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

