# def.yaml

## File Metadata
- **Path**: `server/tests/envoy/testdata/records/cross_ref/def.yaml`
- **Size**: 1,190 bytes
- **Language**: yaml
- **Lines**: 49

## Source Code

```yaml
namespace:
  test_ns:
    name: Test Namespace
    modules:
      mod_parent:
        name: Test Namespace Module Parent
        fields:
          name:
            title: Name
          code:
            title: Code
            kind: Number
        source:
          - from: parent_records.csv
            key: ID
            map:
              - column: ID
                skip: true
              - column: name
                field: name
              - column: code
                field: code
      mod_child:
        name: Test Namespace Module Child
        fields:
          user_name:
            title: User Name
          parent:
            title: Parent
            kind: Record
            options:
              module: mod_parent
          alt:
            title: alt
            kind: Record
            options:
              module: mod_child
        source:
          - from: child_records.csv
            key: ID
            map:
              - column: ID
                skip: true
              - column: user_name
                field: user_name
              - column: parent
                field: parent
              - column: alt
                field: alt

```



## Overview

This is a yaml file.

This file contains 49 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

